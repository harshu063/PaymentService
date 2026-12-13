# Payment Service

A Java 21 / Spring Boot payment-attempt service for Event Noti's order journey. It persists attempts and processes verified Stripe callbacks.

## Table of contents

- [What does this service do?](#what-does-this-service-do)
- [Services in this project](#services-in-this-project)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [How to run](#how-to-run)
- [Verification](#verification)
- [Current scope](#current-scope)
- [Author](#author)

## What does this service do?

- `POST /payments` creates an idempotent checkout attempt for an order; `GET /payments/{paymentId}` reads an attempt owned by the caller.
- `POST /stripe/webhook` verifies provider signatures and processes duplicate/out-of-order callbacks against persisted state.
- Records payment lifecycle/outcome events in a MySQL outbox. The Kafka publisher is opt-in (`PAYMENT_KAFKA_OUTBOX_ENABLED=true`), publishing to `payments.outcomes.v1` and `payments.lifecycle.v1`.
- Consults order-service for order ownership and amount. Stripe credentials are required for real checkout.

## Services in this project

| Repository | Responsibility |
| --- | --- |
| [API-GATEWAY](https://github.com/harshu063/API-GATEWAY) | Public routing, bearer-token enforcement, optional browser OIDC session. |
| [AuthenticationService](https://github.com/harshu063/AuthenticationService) | OIDC issuer, accounts, registration, sign-in and password recovery. |
| [products-categories-service](https://github.com/harshu063/products-categories-service) | Catalog products/categories backed by MySQL. |
| [order-service](https://github.com/harshu063/order-service) | Customer orders, idempotent creation, order state. |
| [PaymentService](https://github.com/harshu063/PaymentService) | Payment attempts, Stripe checkout/webhooks, payment events. |
| [notification-service](https://github.com/harshu063/notification-service) | Kafka event intake and durable notification inbox; channel delivery is planned. |
| [service-discovery](https://github.com/harshu063/service-discovery) | Optional Eureka service registry. |
| [event-noti-frontend](https://github.com/harshu063/event-noti-frontend) | Browser workspace and operations-console UI. |

## Getting started

Install Java 21 and Docker. Copy the *names* from [`.env.example`](.env.example) into your local environment and supply your own values. Never commit API keys or webhook secrets.

```powershell
git clone https://github.com/harshu063/PaymentService.git
cd PaymentService
docker compose up -d payment-db
.\mvnw.cmd test
```

The Compose file requires `PAYMENT_DB_PASSWORD` and `PAYMENT_DB_ROOT_PASSWORD` in the environment. Start AuthenticationService and order-service for live authenticated checkout.

## Configuration

| Setting | Purpose |
| --- | --- |
| `PAYMENT_DB_URL`, `PAYMENT_DB_USERNAME`, `PAYMENT_DB_PASSWORD` | MySQL/Flyway persistence. |
| `PAYMENT_SERVER_PORT` | HTTP port; default 8084. |
| `AUTH_ISSUER_URI`, `AUTH_JWK_SET_URI`, `AUTH_AUDIENCE` | JWT validation. |
| `ORDER_SERVICE_URL` | Order lookup; local default 8083. |
| `STRIPE_ENABLED`, `STRIPE_API_KEY`, `STRIPE_WEBHOOK_SECRET` | Stripe adapter and signed callback verification. |
| `PAYMENT_SUCCESS_URL`, `PAYMENT_CANCEL_URL` | Checkout return destinations. |
| `KAFKA_BOOTSTRAP_SERVERS`, `PAYMENT_KAFKA_OUTBOX_ENABLED` | Optional event publishing. |

Set `STRIPE_ENABLED=false` for a non-charging local start; checkout creation then remains unavailable.

## How to run

```powershell
.\mvnw.cmd spring-boot:run
```

When enabling Kafka publication, start a broker and provision the configured topics first. Configure the API Gateway's `PAYMENT_SERVICE_URI` to this service's actual port (8084 locally).

## Verification

```powershell
.\mvnw.cmd test
curl.exe -i http://localhost:8084/payments/example
```

A 401 without a bearer token is expected. Use the test suite for idempotency, persistence, and callback behavior.

## Current scope

Persisted attempts, verified webhook processing, and opt-in outbox publication exist. Real provider checkout requires valid Stripe configuration; do not infer a complete production settlement/reconciliation process from these endpoints.

## Author

Harsh Gehlot
