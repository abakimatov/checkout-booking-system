# Карта сервисов

Взаимодействие четырёх сервисов зоны ответственности между собой и со смежными системами. Обоснование границ — в [`../04-service-decomposition.md`](../04-service-decomposition.md).

## Диаграмма

```mermaid
flowchart TB
    web["Веб-приложение бронирования"]

    subgraph ours ["Зона ответственности команды"]
        order["order-service<br/>заказ, пассажиры,<br/>услуги, сумма"]
        checkout["checkout-service<br/>сага оформления"]
        payment["payment-service<br/>списания и возвраты"]
        ticketing["ticketing-service<br/>выпуск билетов"]
    end

    anc["Сервис доп. услуг<br/>внутренний контур,<br/>чужая зона ответственности"]
    inv["Инвентарь рейсов"]
    psp["PSP"]
    gds["GDS"]
    notify["Сервис уведомлений"]

    web -->|"операции заказа, POST /pay"| order
    order -->|"StartCheckout:<br/>orderId, сумма, состав,<br/>ключ идемпотентности"| checkout
    order -->|"подбор предложений"| anc
    checkout -->|"ReserveSeat:<br/>рейс, место, orderId"| inv
    checkout -->|"ChargeOrder:<br/>orderId, сумма, валюта"| payment
    checkout -->|"IssueTicket:<br/>рейс, тариф, минимум<br/>данных пассажиров"| ticketing
    checkout -->|"ConfirmAncillaries:<br/>orderId, состав услуг"| anc
    payment -->|"списание, возврат"| psp
    psp -->|"вебхук о результате"| payment
    ticketing -->|"выпуск, отмена"| gds
    payment -->|"событие PaymentCompleted"| checkout
    checkout -->|"событие OrderCompleted<br/>либо OrderCancelled"| order
    checkout -->|"событие OrderCompleted"| notify
```

Каждая стрелка внутри зоны ответственности несёт данные явно: получатель не читает чужое хранилище и не достраивает недостающие поля запросом к владельцу. Обратные связи оформлены событиями — `payment-service` сообщает о результате списания, `checkout-service` сообщает заказу о терминальном состоянии саги.

## Направление зависимостей и DIP

`checkout-service` содержит правила процесса и является высокоуровневым модулем. Прямая зависимость от способов выполнения шагов означала бы, что смена платёжного провайдера или поставщика тикетинга затрагивает код саги. Зависимость инвертирована: домен саги объявляет порты, инфраструктурные адаптеры их реализуют.

```mermaid
flowchart LR
    subgraph domain ["checkout-service: домен, пакет checkout"]
        saga["Saga"]
        p1["PaymentPort"]
        p2["TicketIssuerPort"]
        p3["SeatReservationPort"]
    end

    subgraph infra ["checkout-service: инфраструктура"]
        a1["paymentclient.Adapter"]
        a2["ticketingclient.Adapter"]
        a3["inventoryclient.Adapter"]
    end

    saga --> p1
    saga --> p2
    saga --> p3
    a1 -.->|"реализует"| p1
    a2 -.->|"реализует"| p2
    a3 -.->|"реализует"| p3
    a1 -->|"HTTP"| payment["payment-service"]
    a2 -->|"HTTP"| ticketing["ticketing-service"]
    a3 -->|"HTTP"| inv["Инвентарь рейсов"]
```

Порт объявлен в доменном пакете и описан в терминах заказа и суммы, а не запросов к провайдеру. Оркестратор принимает порты через конструктор и не знает ни об HTTP, ни об адресах сервисов.

```go
// checkout-service, пакет checkout — домен
package checkout

type ChargeRequest struct {
	OrderID        string
	Amount         Money
	IdempotencyKey string
}

type PaymentPort interface {
	Charge(ctx context.Context, req ChargeRequest) (PaymentResult, error)
	Refund(ctx context.Context, req RefundRequest) (RefundResult, error)
}

type Saga struct {
	payments PaymentPort
	tickets  TicketIssuerPort
	seats    SeatReservationPort
}

func NewSaga(payments PaymentPort, tickets TicketIssuerPort, seats SeatReservationPort) *Saga {
	return &Saga{payments: payments, tickets: tickets, seats: seats}
}

func (s *Saga) charge(ctx context.Context, order Order) error {
	res, err := s.payments.Charge(ctx, ChargeRequest{
		OrderID:        order.ID,
		Amount:         order.Total,
		IdempotencyKey: order.CheckoutKey,
	})
	if err != nil {
		return s.compensate(ctx, order, err)
	}
	return s.advance(ctx, order, res)
}
```

Адаптер лежит в инфраструктурном пакете и импортирует домен, а не наоборот:

```go
// checkout-service, пакет paymentclient — инфраструктура
package paymentclient

type Adapter struct {
	baseURL string
	client  *http.Client
}

var _ checkout.PaymentPort = (*Adapter)(nil)

func (a *Adapter) Charge(ctx context.Context, req checkout.ChargeRequest) (checkout.PaymentResult, error) {
	var res checkout.PaymentResult
	err := a.post(ctx, "/payments", req, &res)
	return res, err
}

func (a *Adapter) Refund(ctx context.Context, req checkout.RefundRequest) (checkout.RefundResult, error) {
	var res checkout.RefundResult
	err := a.post(ctx, "/refunds", req, &res)
	return res, err
}
```

Сборка выполняется в точке входа сервиса: `checkout.NewSaga(paymentclient.New(cfg.PaymentURL), ticketingclient.New(cfg.TicketingURL), inventoryclient.New(cfg.InventoryURL))`.

Практические следствия: смена PSP меняет `payment-service` и не затрагивает сагу; переход на другого поставщика тикетинга меняет `ticketing-service` и адаптер, но не порядок шагов и не правила компенсаций; сага тестируется на подставных реализациях портов без обращения к внешним системам.
