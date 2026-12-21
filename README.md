# IBKR Facade
## Interactive Brokers API wrapper and trading toolbox

This project is built around the [Interactive Brokers TWS API](https://interactivebrokers.github.io/tws-api/) for Java.
With a running TWS or IB Gateway it works as a REST gateway to the market, a market data source for time series
analysis (Redis TimeSeries) or a trading bot framework. It's based on Spring Boot 4 and Java 21+.

It is designed to be the broker layer of an agent based system: an internal service, reachable only on a private
Docker network, in front of a containerized IB Gateway (paper account by default).

A short presentation (in Hungarian) about the goal, the architecture and the usage of the project:
[IBKR Facade – bemutató](https://claude.ai/artifact/1iDAMCEKckXBbJvAV9rJk7).

**In this project you'll find:**

- The TWS API exposed to a REST API ([OpenAPI spec](docs/openapi.yaml), Swagger UI at `/ibkr/swagger-ui/index.html`)
    - instrument search, contract details, option chain
    - options of a VIX future with conids, live quotes and the IBKR model greeks
    - market data subscription and latest prices (with sizes, volume, open interest, previous close), historical
      OHLCV bars
    - futures chain, calendar spread quotes (from the legs and from the exchange listed spread)
    - account summary (NAV, cash, buying power, margin), positions with market value and P&L
    - **idempotent** order placement, order status with fills and commissions, cancellation
    - news providers, headlines and articles (if the account has news subscriptions)
- Safety by default: no order on a live account unless explicitly allowed, no order without a recent market price,
  optional read / write API tokens, sample strategies disabled
- Market data streamed into Redis TimeSeries
- Docker image and a Docker Compose stack with IB Gateway (paper, automatic login and daily restart by IBC) and Redis 8
- Structured JSON logs with trace id propagation, health endpoint with the TWS connection state

## Architecture

The diagrams below are [Mermaid](https://mermaid.js.org/) diagrams, rendered by GitHub.

### Deployment

The facade is the only component that talks to the IB Gateway. Its clients (eg. an agent or an MCP server) join the
internal `ibkr-backend` Docker network and call the REST API; only the gateway can reach the internet.

```mermaid
flowchart LR
    subgraph clients["Clients"]
        agent["Agent / MCP server<br/>(container on ibkr-backend)"]
        dev["Developer on the host<br/>(docker-compose.expose.yml)"]
    end
    subgraph backend["ibkr-backend network (internal, no internet access)"]
        facade["ibkrfacade<br/>Spring Boot REST API<br/>:8082/ibkr"]
        redis[("Redis 8<br/>RedisTimeSeries<br/>:6379")]
        gw["ib-gateway<br/>IB Gateway + IBC<br/>:4004 paper / :4003 live"]
    end
    ib(("IBKR servers"))
    agent -- "HTTP + Bearer token" --> facade
    dev -. "127.0.0.1:8082" .-> facade
    facade -- "TWS API socket" --> gw
    facade -- "time series, contract cache,<br/>order idempotency keys" --> redis
    gw -- "egress network" --> ib
```

With [docker-compose.host-tws.yml](docker-compose.host-tws.yml) the `ib-gateway` container is not started and the
facade connects to a TWS / IB Gateway running on the docker host instead, see
[below](#using-a-tws--ib-gateway-running-on-the-host).

### Layers and components

```mermaid
flowchart TB
    client(["REST client"])
    filters["<b>Servlet filters</b><br/>TraceIdFilter: traceparent / X-Trace-Id → log trace_id<br/>ApiTokenFilter: read / write Bearer token"]
    web["<b>web: REST controllers</b><br/>Contract, MarketData, Option, History, Account, Position, Order, News<br/>ApiExceptionHandler: RFC 9457 problem details"]
    services["<b>Domain services</b><br/>ContractManager, TradingSession, MarketData, ComboMarketData, Spread, OptionChain, History<br/>Account, PositionManager, News<br/>OrderService (safety checks), OrderManagerService (order book in memory)"]
    strategy["<b>strategy</b><br/>optional samples"]
    tws["<b>tws: TWS API adapter</b><br/>TwsConnection: connect, reconnect, order ids<br/>TwsRequestRegistry: request id → pending result<br/>TwsCallbackHandler: EWrapper callbacks"]
    data["<b>data: Redis access</b><br/>TimeSeriesHandler: stream:conid:BID|ASK|LAST<br/>ContractRepository: contract:conid<br/>RedisIdempotencyStore: ibkr:order:client:id"]
    health["<b>observability</b><br/>TwsHealthIndicator → /actuator/health"]
    gw[("TWS / IB Gateway")]
    redis[("Redis")]

    client --> filters --> web --> services
    strategy -.-> services
    services --> tws
    services --> data
    health --> tws
    tws <-- "socket: requests / callbacks" --> gw
    data --> redis
```

- **web**: thin REST controllers, request validation and the [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) error
  mapping (`ApiExceptionHandler`).
- **services**: the business logic: contract resolution and caching, market data subscriptions, the order safety
  checks, the account, position and order state kept in memory.
- **tws**: the only place that knows the TWS socket. The TWS API is asynchronous: a request is sent with an id, and
  the answer arrives later on the reader thread through the `EWrapper` callbacks. `TwsRequestRegistry` turns this into
  blocking calls with a timeout (`IBKR_TWS_REQUEST_TIMEOUT`) for the REST layer. Request ids start from 1 000 000 000,
  so they never collide with the order ids.
- **data**: Redis through Jedis (RedisTimeSeries, idempotency keys) and Spring Data Redis (contract cache).

### Core classes (UML)

```mermaid
classDiagram
    direction LR
    class TwsConnection {
        -EClientSocket client
        -AtomicInteger nextOrderId
        -List~String~ accounts
        +client() EClientSocket
        +isReady() boolean
        +hasFarmConnectivity() boolean
        +allocateOrderId() int
        +getAccountMode() AccountMode
    }
    class AccountMode {
        <<enumeration>>
        PAPER
        LIVE
        UNKNOWN
    }
    class TwsCallbackHandler {
        <<EWrapper>>
        +nextValidId(orderId)
        +tickPrice(tickerId, field, price)
        +contractDetails(reqId, details)
        +orderStatus(orderId, status, ...)
        +error(id, code, message)
    }
    class TwsRequestRegistry {
        +nextId() int
        +call(sender) List
        +addItem(requestId, item)
        +complete(requestId)
        +fail(requestId, exception)
        +failAll(exception)
    }
    class ContractManagerService {
        +searchContract(query) List
        +getContractHolder(conid) ContractHolder
        +getLastPriceByConid(conid, maxAge) MarketPrice
        +getLastPrices(conids) List
        +getFuturesChain(...) List
    }
    class MarketDataService {
        +subscribe(contract) int
        +unsubscribe(conid) boolean
        +latestPrice(conid) MarketPrice
        +awaitQuote(contract, maxAge, maxWait) MarketPrice
        +modelGreeks(conid) OptionGreeks
    }
    class OrderService {
        +place(PlaceOrderRequest) OrderResult
        +cancel(orderId) OrderResponse
        +getByClientOrderId(id) OrderResponse
    }
    class OrderManagerService {
        +register(OrderRecord) OrderRecord
        +transmit(record, contract, order)
        +cancel(orderId)
        +getActiveOrders() List
    }
    class OrderRecord {
        -int orderId
        -String clientOrderId
        -String status
        +isActive() boolean
        +toResponse(duplicate) OrderResponse
    }
    class IdempotencyStore {
        <<interface>>
        +reserve(OrderReservation) boolean
        +find(clientOrderId) Optional
    }
    class RedisIdempotencyStore
    class TimeSeriesHandler {
        +createStream(conid, contract)
        +addToStream(conid, value, tickType) long
        +latest(conid, tickType) TSElement
    }
    class ContractRepository {
        <<CrudRepository>>
    }
    class ContractHolder {
        +Integer conid
        +Contract contract
        +ContractDetails details
    }
    class MarketPrice {
        <<record>>
        +Double bid
        +Double ask
        +Double last
        +boolean stale
    }

    IdempotencyStore <|.. RedisIdempotencyStore
    TwsConnection --> AccountMode
    TwsConnection --> TwsRequestRegistry : failAll() on disconnect
    TwsCallbackHandler --> TwsConnection : nextValidId, managedAccounts
    TwsCallbackHandler --> TwsRequestRegistry : addItem / complete / fail
    TwsCallbackHandler --> MarketDataService : ticks
    TwsCallbackHandler --> OrderManagerService : order events
    ContractManagerService --> TwsRequestRegistry
    ContractManagerService --> MarketDataService
    ContractManagerService --> ContractRepository
    ContractRepository ..> ContractHolder : stores
    MarketDataService --> TimeSeriesHandler
    MarketDataService ..> MarketPrice : creates
    OrderService --> TwsConnection
    OrderService --> ContractManagerService
    OrderService --> MarketDataService
    OrderService --> OrderManagerService
    OrderService --> IdempotencyStore
    OrderManagerService "1" o-- "*" OrderRecord
```

### TWS connection lifecycle

`TwsConnection` connects at startup without blocking it, and retries every `IBKR_TWS_RECONNECT_INTERVAL` (10s). The
API is *ready* when TWS sent the first `nextValidId`. Then a `TwsConnectedEvent` is published: the services restore
their market data subscriptions, the account summary, the positions and request the open / completed orders and the
executions of the day.

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connected : eConnect() succeeds
    Disconnected --> Disconnected : not reachable, retry after reconnect-interval
    Connected --> Ready : nextValidId() / TwsConnectedEvent
    Ready --> NoIbConnectivity : error 1100 (gateway lost the IB servers)
    NoIbConnectivity --> Ready : 1101 / 1102 restored (1101: subscriptions requested again)
    Ready --> Disconnected : connectionClosed() (eg. daily restart), pending requests fail
    NoIbConnectivity --> Disconnected : connectionClosed()
    note right of Ready
        /actuator/health "tws" is UP only here.
        Orders need Ready and a known account mode.
    end note
```

### Reading a price: `GET /price/{conid}`

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant API as ContractController
    participant CMS as ContractManagerService
    participant MDS as MarketDataService
    participant R as Redis
    participant TWS as TWS / IB Gateway
    C->>API: GET /price/265598?max_age=60
    API->>CMS: getLastPriceByConid(conid, 60s)
    alt not subscribed yet
        CMS->>R: contract:265598 (cache)
        opt unknown conid
            CMS->>TWS: reqContractDetails
            TWS-->>CMS: contractDetails (404 CONTRACT_NOT_FOUND if none)
            CMS->>R: save contract:265598
        end
        CMS->>MDS: subscribe(contract)
        MDS->>R: TS.CREATE stream:265598:BID|ASK|LAST
        MDS->>TWS: reqMktData
        loop until a quote or IBKR_PRICE_QUOTE_WAIT (3s)
            TWS-->>MDS: tickPrice (callback)
            MDS->>R: TS.ADD stream:265598:BID / ASK / LAST
        end
    end
    CMS->>MDS: latestPrice(conid)
    MDS->>R: TS.GET stream:265598:BID / ASK / LAST
    MDS-->>CMS: MarketPrice (stale, quote_age_seconds, sizes from memory)
    alt older than max_age
        CMS-->>C: 422 STALE_MARKET_DATA
    else
        CMS-->>C: 200 MarketPrice
    end
```

### Placing an order: `POST /order`

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant F as ApiTokenFilter
    participant OS as OrderService
    participant IS as RedisIdempotencyStore
    participant MDS as MarketDataService
    participant OMS as OrderManagerService
    participant TWS as TWS / IB Gateway
    C->>F: POST /order (Bearer write token)
    F->>OS: place(request)
    OS->>OS: validate prices for the order type (400)
    OS->>IS: find(client_order_id)
    alt already reserved
        OS-->>C: 200 existing order, duplicate=true (409 CLIENT_ORDER_ID_REUSED if the parameters differ)
    else new client_order_id
        OS->>OS: connection ready, IB servers reachable, account mode known (503)
        OS->>OS: live account only with IBKR_ALLOW_LIVE=true (403)
        OS->>OS: account managed by the gateway (400), contract known (404)
        OS->>MDS: awaitQuote(contract, max-quote-age, quote-wait)
        MDS-->>OS: MarketPrice (422 MARKET_DATA_UNAVAILABLE without a recent bid/ask)
        OS->>IS: reserve: SET ibkr:order:client:id NX EX 30d
        OS->>OMS: register + transmit
        OMS->>TWS: placeOrder(orderId, contract, order with orderRef=client_order_id)
        TWS-->>OMS: openOrder / orderStatus (waits at most IBKR_ORDER_ACK_TIMEOUT)
        OS-->>C: 201 Created, Location: /orders/{orderId}
    end
```

### Order statuses

```mermaid
stateDiagram-v2
    [*] --> PendingSubmit : placeOrder sent
    PendingSubmit --> PreSubmitted
    PendingSubmit --> Submitted
    PreSubmitted --> Submitted
    Submitted --> Filled
    PreSubmitted --> Filled
    Submitted --> PendingCancel : DELETE /orders/{orderId}
    PreSubmitted --> PendingCancel : DELETE /orders/{orderId}
    PendingCancel --> Cancelled
    PendingSubmit --> Rejected : TWS error before acknowledgement
    Submitted --> Inactive
    Filled --> [*]
    Cancelled --> [*]
    Rejected --> [*]
    Inactive --> [*]
    note left of PendingSubmit
        Active (GET /orders/active, cancellable):
        PendingSubmit, ApiPending, PreSubmitted,
        Submitted, PendingCancel.
        Unknown: the client_order_id is reserved,
        but TWS doesn't know the order. It is never re-sent.
    end note
```

## Quick start with Docker Compose (paper account)

Prerequisites: Docker with Compose v2, an IBKR account with a paper trading user.

```bash
cp .env.example .env
# edit .env: TWS_USERID / TWS_PASSWORD of the paper user, REDIS_PASSWORD,
# IBKR_SECURITY_READ_TOKEN / IBKR_SECURITY_WRITE_TOKEN (eg. openssl rand -hex 32)
docker compose up -d --build
docker compose logs -f ibkrfacade
```

The stack:

| Service | Image | Notes |
|---|---|---|
| `ib-gateway` | `ghcr.io/gnzsnz/ib-gateway:10.50.1f` | IB Gateway + IBC, `TRADING_MODE=paper`, daily restart (`AUTO_RESTART_TIME`), API on `ib-gateway:4004` (paper) |
| `redis` | `redis:8.8.3` | Redis 8 has RedisTimeSeries built in, password protected, persistent volume |
| `ibkrfacade` | built from `Dockerfile` | REST API on `ibkrfacade:8082/ibkr`, non-root, health check |

Nothing is published to the host: the services share the internal `ibkr-backend` network (no internet access), only
the gateway has an extra network to reach the IB servers. Other containers (eg. an MCP server) join the
`ibkr-backend` network and call `http://ibkrfacade:8082/ibkr`.

To call the API from the host during development, publish the REST port on `127.0.0.1`:

```bash
docker compose -f docker-compose.yml -f docker-compose.expose.yml up -d
curl -H "Authorization: Bearer $IBKR_SECURITY_READ_TOKEN" http://localhost:8082/ibkr/account/summary
curl http://localhost:8082/ibkr/actuator/health
```

### Using a TWS / IB Gateway running on the host

Instead of the `ib-gateway` container the facade can connect to a TWS (or IB Gateway) running on the docker host,
eg. the desktop TWS during development. The [docker-compose.host-tws.yml](docker-compose.host-tws.yml) override
doesn't start `ib-gateway` and points the facade to `host.docker.internal:7497` (paper TWS; live: 7496, IB Gateway:
4002 / 4001, set `HOST_TWS_PORT`). The internal network can't reach the host, so the facade joins an extra network
with a fixed address (`HOST_TWS_CLIENT_IP`, default `172.31.250.10`).

The facade reaches the host through the gateway of this network (`host.docker.internal` = `172.31.250.1`, see
`HOST_TWS_GATEWAY`), so the connection always comes from `172.31.250.10`. That is the address TWS and the firewall
see, not the docker host address (`172.17.0.1`).

Setup on the host:

1. TWS: *File > Global Configuration > API > Settings*
   - check *Enable ActiveX and Socket Clients*, *Socket port* `7497` (paper)
   - uncheck *Allow connections from localhost only*
   - add `172.31.250.10` to the *Trusted IPs* (otherwise TWS asks to accept every connection)
2. Firewall: if the host drops incoming traffic (eg. ufw with the default deny policy, the connection times out and
   `[UFW BLOCK] ... DPT=7497` shows up in `journalctl -k`), allow only the facade to reach the API port:
   ```bash
   sudo ufw allow from 172.31.250.10 to any port 7497 proto tcp comment 'ibkrfacade -> TWS'
   ```

Troubleshooting (the `tws` component of `/actuator/health` stays DOWN):

- Test the TCP connection from the container:
  `docker exec ibkrfacade-ibkrfacade-1 bash -c '</dev/tcp/host.docker.internal/7497' && echo OK`.
  A timeout means the packets don't get through. If the TCP connection works but the API doesn't, check the TWS
  settings above.
- Firewall: `journalctl -k | grep 'DPT=7497'` shows the blocked packets with their real source address.
- Duplicate subnet: if Docker stops while the stack is starting, a bridge can be left behind with the same subnet.
  The host then sends the TWS replies to that dead bridge: TWS accepts the packets, but the container gets a timeout.
  `ip -4 route | grep 172.31.250` must list exactly one route. Delete the extra bridge, which isn't listed in
  `docker network ls` and is usually `linkdown`: `sudo ip link delete br-<id>`.

```bash
docker compose -f docker-compose.yml -f docker-compose.host-tws.yml -f docker-compose.expose.yml up -d --build
```

To make it the default, set `COMPOSE_FILE` in `.env` (see `.env.example`), then a plain `docker compose up -d` is
enough. `TWS_USERID` / `TWS_PASSWORD` are still required by the base file, but unused in this mode: any placeholder
will do.

The facade connects automatically when the gateway is ready, and reconnects after the daily restart.
Secrets are only read from the environment (`.env` is git-ignored), nothing is stored in the image. For the gateway
password you can also use Docker secrets (`TWS_PASSWORD_FILE`), see the
[ib-gateway image docs](https://github.com/gnzsnz/ib-gateway-docker#credentials).

Paper accounts often have no live market data. Share the subscriptions of the live account with the paper account
([how to](https://interactivebrokers.github.io/tws-api/market_data.html#paper_sharing)), or set
`IBKR_MARKET_DATA_TYPE=3` for delayed data.

## Configuration

Every property can be set through environment variables (Spring relaxed binding). The most important ones:

| Environment variable | Default | Description |
|---|---|---|
| `IBKR_TWS_HOST` / `IBKR_TWS_PORT` | `localhost` / `4002` | TWS / IB Gateway API endpoint (compose: `ib-gateway` / `4004`) |
| `IBKR_TWS_CLIENT_ID` | `1` | API client id, unique per gateway |
| `IBKR_TWS_RECONNECT_INTERVAL` | `10s` | Delay between two connection attempts |
| `IBKR_TWS_REQUEST_TIMEOUT` | `15s` | How long a request (contract details, search, account summary, news, ...) waits for TWS (504 `TWS_TIMEOUT`) |
| `IBKR_HISTORY_TIMEOUT` | `60s` | How long `GET /history` waits for the bars |
| `IBKR_ACCOUNT` | first managed account | Account of the portfolio updates (market value and P&L of `GET /positions`) |
| `IBKR_ALLOW_LIVE` | `false` | Orders are rejected (403 `LIVE_TRADING_DISABLED`) on a live account unless `true` |
| `IBKR_STRATEGIES_ENABLED` | `false` | Loads the sample strategies (`SampleSaver`, `TrendTradingStrategy`) |
| `IBKR_MARKET_DATA_TYPE` | `1` | 1 live, 2 frozen, 3 delayed, 4 delayed frozen |
| `IBKR_TICK_BY_TICK_STREAM` | `false` | Stream the bid / ask with `reqTickByTickData` instead of `reqMktData`. Then only the bid, ask and their sizes are received: no `last`, volume, statistics or option greeks |
| `IBKR_PRICE_STALE_AFTER` | `IBKR_ORDER_MAX_QUOTE_AGE` | `GET /price` reports `stale: true` if the latest bid/ask is older than this |
| `IBKR_PRICE_QUOTE_WAIT` | `3s` | How long `GET /price` waits for the first quote of a not yet subscribed instrument |
| `IBKR_SPREAD_MAX_SUBSCRIPTIONS` | `10` | Market data subscriptions kept for exchange listed spreads (`GET /spread`) |
| `IBKR_OPTION_MAX_SUBSCRIPTIONS` | `60` | Option market data subscriptions kept by `GET /options/chain`, the least recently requested chain is cancelled first |
| `IBKR_OPTION_CHAIN_CACHE_TTL` | `12h` | How long the option contracts of an expiration are cached by `GET /options/chain` |
| `IBKR_ORDER_MAX_QUOTE_AGE` | `15m` | An order needs a bid/ask not older than this (`0` disables the age check) |
| `IBKR_ORDER_QUOTE_WAIT` | `3s` | How long to wait for the first quote of a not yet subscribed instrument |
| `IBKR_ORDER_ACK_TIMEOUT` | `3s` | How long `POST /order` and `DELETE /orders/{orderId}` wait for the first answer of TWS |
| `IBKR_ORDER_IDEMPOTENCY_TTL` | `30d` | How long a `client_order_id` is kept in Redis |
| `IBKR_SECURITY_ENABLED` | `false` (compose: `true`) | Bearer token authentication |
| `IBKR_SECURITY_READ_TOKEN` / `IBKR_SECURITY_WRITE_TOKEN` | | Read-only and read-write tokens (min. 16 characters, they must differ; the write token is mandatory when the authentication is enabled) |
| `IBKR_SECURITY_PUBLIC_DOCS` | `true` | `/v3/api-docs` and the Swagger UI without token |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` | `localhost` / `6379` / | Redis connection |
| `REDIS_DEFAULT_RETENTION` | `3600000` | Retention of the price time series (ms) |
| `SERVER_PORT` | `8082` | REST port (context path `/ibkr`) |
| `LOGGING_STRUCTURED_FORMAT_CONSOLE` | (image: `ecs`) | JSON logs: `ecs`, `logstash` or `gelf` |

See [application.properties](src/main/resources/application.properties) for the full list.

## REST API

All paths are relative to `/ibkr`. Errors are [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem details
with a machine readable `code`:

```json
{"status": 422, "title": "Unprocessable Content", "code": "MARKET_DATA_UNAVAILABLE", "detail": "No market price (bid/ask) for conid 265598, no order is placed"}
```

Codes common to every endpoint: 400 `BAD_REQUEST` / `VALIDATION_FAILED` (invalid parameters), 401 `UNAUTHORIZED`,
403 `INSUFFICIENT_SCOPE`, 404 `CONTRACT_NOT_FOUND`, 502 `TWS_ERROR` (with `tws_error_code`), 503 `TWS_NOT_CONNECTED`,
504 `TWS_TIMEOUT`.

| Method | Path | Description |
|---|---|---|
| GET | `/search?query=` | Instrument search |
| GET | `/contract/{conid}` | Contract details (unknown conids are resolved through TWS, 404 if there's no such contract) |
| GET | `/contract/{conid}/session?hours=liquid` | Market open / `next_open` / `next_close`, see [Trading session](#trading-session) |
| GET | `/subscribe/{conid}` | Market data subscription (stream into Redis) |
| GET | `/price/{conid}?max_age=` | Latest bid / ask / last with timestamps and freshness, see [Prices](#prices) |
| POST | `/price?max_age=` | Same as `GET /price/{conid}`, the contract is given in the body (only its `conid` is used); allowed with the read token |
| GET | `/prices?conids=1,2,3` | Latest prices of several instruments (at most 100) in one request |
| GET | `/futures/chain?symbol=VIX&exchange=CFE&trading_class=VX&currency=USD&include_expired=false` | Futures of an underlying ordered by expiration, see [Futures](#futures-and-calendar-spreads) |
| GET | `/spread?near={conid}&far={conid}` | Calendar spread of two futures, see [Futures](#futures-and-calendar-spreads) |
| GET | `/history/{conid}?duration=1 M&barSize=1 day&whatToShow=TRADES&useRth=true` | OHLCV bars, times in the exchange time zone |
| GET | `/options/chain?future_conid=&product=VIX&strike_range=0.25&max_strikes=15&rights=C,P` | Options expiring with a VIX future, with conids, quotes and model greeks, see [Options](#options-of-a-vix-future) |
| GET | `/optionChain/{conid}` | Expirations and strikes of the options of an underlying (no conids, no prices) |
| GET | `/account/summary?account=` | NAV, cash, available funds, buying power, margin requirements, currency, `timestamp` (query), `updated_at` (last update from TWS) |
| GET | `/positions` | Positions with average cost, market price, market value, unrealized / realized P&L (the market values and P&L of one account, see `IBKR_ACCOUNT`) |
| POST | `/order` | Place an order (**write token**) |
| GET | `/orders`, `/orders?client_order_id=`, `/orders/active`, `/orders/{orderId}` | Order status, filled quantity, average fill price, commission, executions |
| DELETE | `/orders/{orderId}` | Cancel an order (**write token**) |
| GET | `/news/providers`, `/news/{conid}?providers=BRFG+DJNL&limit=20&start=&end=`, `/news/article/{provider}/{articleId}` | News providers, headlines (`limit` 1-300, every provider by default; the provider codes are separated by `+`, `,` or a space), article text |
| GET | `/actuator/health`, `/actuator/info` | Health including the TWS connection (`tws`) and Redis, always public |

### Prices

```json
{"conid": 265598, "bid": 345.0, "ask": 345.01, "last": 345.0016, "quote_time": "2026-10-15T15:22:17Z",
 "quote_age_seconds": 4, "stale": false, "market_data_type": "LIVE", "subscribed": true, "stream_error": null, ...}
```

- The prices come from the Redis time series, they may be old (eg. from before a restart of the facade, or outside
  of the trading hours). **Check `stale`**: it's `true` if there is no bid/ask, or the latest one is older than
  `IBKR_PRICE_STALE_AFTER` (default: `IBKR_ORDER_MAX_QUOTE_AGE`, 15m). `quote_age_seconds` is the age of `quote_time`.
- Without a market data subscription the instrument is subscribed automatically, and the request waits at most
  `IBKR_PRICE_QUOTE_WAIT` (3s) for the first quote. Without a TWS connection the cached price is returned.
- `max_age` (seconds): an older price (or no price) is rejected with 422 `STALE_MARKET_DATA`.
- `market_data_type`: `LIVE`, `FROZEN`, `DELAYED` or `DELAYED_FROZEN`, as reported by TWS for the subscription.
  A paper account without shared live market data gets `DELAYED` data.
- An unknown conid is 404 `CONTRACT_NOT_FOUND`.
- `bid_size`, `ask_size`, `last_size`, `volume`, `open_interest`, `close` (previous close, for futures the
  previous settlement price), `open`, `high`, `low` are the latest values sent by TWS. They are kept in memory only:
  null after a restart of the facade until TWS sends them again. `mid` and `spread` (ask - bid) are computed.
- Indices have no bid/ask: their `quote_basis` is `LAST`, so `quote_time`, `quote_age_seconds` and `stale` are
  based on the latest value of the index (`last`).
- `GET /prices?conids=` returns the same for several instruments in the order of the conids. The ones without
  subscription are subscribed, the request waits at most `IBKR_PRICE_QUOTE_WAIT` altogether for their first quotes.
  Every subscription uses a market data line of the account (100 by default).

### Futures and calendar spreads

`GET /futures/chain?symbol=VIX&exchange=CFE&trading_class=VX` lists the futures of an underlying ordered by
expiration (`last_trade_date`, `contract_month`, `real_expiration_date`, `local_symbol`, `multiplier`, `min_tick`),
`underlying_conid` is the conid of the underlying index. Without `trading_class` every future of the symbol is
returned: for VIX `VX` is the monthly contract, `VX01`..`VX53` are the weekly ones. With `include_expired=true` the
expired contracts are listed too (TWS knows the ones expired in the last two years); `GET /history/{conid}` works
for them, pass an `endDateTime` not later than the expiration.

`GET /spread?near={conid}&far={conid}` is the calendar spread of two futures of the same underlying, quoted as far
minus near (buying the spread = buying the far, selling the near leg):

```json
{"near_conid": 1001, "far_conid": 1002, "near": {"bid": 17.05, "ask": 17.1, "...": "..."}, "far": {"bid": 18.35, "ask": 18.4, "...": "..."},
 "synthetic": {"bid": 1.25, "ask": 1.35, "mid": 1.3, "last": 1.25, "close": 1.2, "stale": false},
 "native": {"bid": 1.29, "ask": 1.31, "mid": 1.3, "bid_size": 85, "ask_size": 60, "stale": false, "subscribed": true, "stream_error": null, "...": "..."}}
```

- `synthetic` is computed from the legs: `ask` = far ask - near bid (the price the spread can be bought at with two
  orders), `bid` = far bid - near ask, `close` = the spread of the previous settlement prices.
- `native` is the quote of the exchange listed spread (a TWS combo: BUY 1 far, SELL 1 near), usually tighter than
  the synthetic one. Its prices may be zero or negative. The quote is kept in memory only, and only the
  `IBKR_SPREAD_MAX_SUBSCRIPTIONS` (10) most recently requested spreads stay subscribed. The first request of a
  spread waits at most `IBKR_PRICE_QUOTE_WAIT` for its first quote.
- 400 `INVALID_SPREAD` if the legs are not two different futures of the same underlying and exchange.

### Options of a VIX future

`GET /options/chain?future_conid={conid}` returns the options expiring together with a VX future, with their conids,
live quotes and the values of the IBKR option model:

```json
{"future_conid": 866999753, "expiration": "20261215", "multiplier": 100, "trading_class": "VIX", "underlying_price": 22.3,
 "options": [{"conid": 868724165, "strike": 22.0, "right": "C", "bid": 2.95, "ask": 3.05, "bid_size": 120, "ask_size": 80,
              "last": 2.99, "quote_age_seconds": 1, "stale": false, "model_iv": 1.16, "model_delta": 0.514,
              "model_gamma": 0.058, "model_vega": 0.024, "model_theta": -0.046, "stream_error": null}, "..."]}
```

- `product=VIX` (default): the monthly VIX index options (`OPT`, trading class `VIX`, the weeklies `VIXW` are
  excluded). They settle to the same SOQ as the future, but IBKR reports the day before the expiration of the future
  as their last trading day: `expiration` is `20261215` for VXZ6 (`20261216`). `product=VX_FOP`: options on the VX
  future itself (`FOP` on CFE); IBKR has no such contracts at the moment, so this is 404 `FOP_NOT_AVAILABLE`.
- Strikes: the `max_strikes` (15) strikes closest to the price of the future (`underlying_price`: mid, or last, or
  previous close) between `F * (1 - strike_range)` and `F * (1 + strike_range)` (0.25), each with the requested
  `rights` (`C,P`). The options are ordered by strike, the call first.
- The contracts are resolved through TWS (`reqContractDetails`) and cached by expiration for
  `IBKR_OPTION_CHAIN_CACHE_TTL` (12h).
- Market data: every option is subscribed, the request waits at most `IBKR_PRICE_QUOTE_WAIT` (3s) altogether for
  the first quotes. **Every option uses a market data line** of the account (100 by default, shared with the futures
  and everything else): this endpoint keeps at most `IBKR_OPTION_MAX_SUBSCRIPTIONS` (60) options subscribed, e.g. two
  expirations with 15 strikes, calls and puts. When a chain needs more lines, the option subscriptions of the least
  recently requested chain are cancelled first, and the strikes which drop out of a chain are cancelled at once.
  Options which were already subscribed by `GET /subscribe` or `GET /prices` are never cancelled here. A single
  request needing more lines than the limit is 400 `OPTION_SUBSCRIPTION_LIMIT`.
- `model_iv`, `model_delta`, `model_gamma`, `model_vega`, `model_theta` come from the IBKR option model
  (`tickOptionComputation`). TWS sends them asynchronously: they can be null in the first response of a new
  subscription, and outside of the trading hours they may take longer.
- A missing market data permission doesn't fail the request: the option has `stream_error` (eg. `354: Requested
  market data is not subscribed`) and `stale: true`. `stale` and `quote_age_seconds` work like in [Prices](#prices).
- Errors: 404 `CONTRACT_NOT_FOUND` (unknown conid), 400 `INVALID_FUTURE` (not a VIX future), 404 `OPTIONS_NOT_FOUND`
  (no options for the expiration), 422 `UNDERLYING_PRICE_UNAVAILABLE` (no price of the future at all).

`GET /optionChain/{conid}` (`reqSecDefOptParams`) only lists the expirations and strikes of an underlying, without
conids and prices.

### Trading session

```json
{"conid": 265598, "hours": "liquid", "time_zone": "US/Eastern", "open": true,
 "next_open": "2026-10-16T13:30:00Z", "next_close": "2026-10-15T20:00:00Z", "as_of": "2026-10-15T15:49:00Z"}
```

Computed from the `liquid_hours` (regular trading hours, default) or the `trading_hours` (`hours=trading`, with the
extended hours) and the `time_zone` of the contract details, so the clients don't have to parse the TWS format.
Times are UTC. `next_close` is the end of the current session if open, otherwise of the next one; `next_open` is
the start of the next session (after the current one, if open). TWS sends the hours about one week ahead: the
cached contract details are requested again when they run out (without TWS connection the cached ones are used, and
`next_open` / `next_close` may be null). An unusable time zone is 502 `TRADING_HOURS_UNAVAILABLE`.

### Account summary

The facade keeps a single account summary subscription (`reqAccountSummary`) open per TWS connection, and the
endpoint returns the latest values; TWS sends the changes every 3 minutes (`updated_at`). The subscription is never
cancelled: IB Gateway 10.50 ignores the protobuf encoded `cancelAccountSummary`, and TWS allows only two active
account summary subscriptions (error 322).

### Orders

```bash
curl -X POST http://localhost:8082/ibkr/order \
  -H "Authorization: Bearer $IBKR_SECURITY_WRITE_TOKEN" -H "Content-Type: application/json" \
  -d '{"client_order_id": "auxin-20261014-0001", "conid": 265598, "action": "BUY", "quantity": 10,
       "order_type": "LMT", "limit_price": 150.25, "tif": "DAY"}'
```

The response contains the IBKR `order_id`, the `status` and the fill information: HTTP 201 with a `Location:
/orders/{orderId}` header for a new order. Fields of the request:

| Field | Required | Description |
|---|---|---|
| `client_order_id` | yes | Idempotency key, at most 64 characters of `A-Z a-z 0-9 . _ : -`, stored in the IBKR `orderRef` |
| `conid` | yes | Contract id |
| `action` | yes | `BUY` or `SELL` |
| `quantity` | yes | Positive number |
| `order_type` | no | `LMT` (**default**), `MKT`, `STP`, `STP_LMT` |
| `limit_price` | for `LMT`, `STP_LMT` | Not allowed for the other types (400 `LIMIT_PRICE_REQUIRED` / `UNEXPECTED_LIMIT_PRICE`) |
| `stop_price` | for `STP`, `STP_LMT` | Not allowed for the other types (400 `STOP_PRICE_REQUIRED` / `UNEXPECTED_STOP_PRICE`) |
| `tif` | no | `DAY` (default), `GTC`, `IOC`, `FOK`, `OPG` |
| `outside_rth` | no | Allow a fill outside of the regular trading hours, default `false` |
| `account` | no | Account id, needed only if the gateway manages several accounts (400 `UNKNOWN_ACCOUNT` if it's not managed) |

Safety rules of `POST /order`:

- **Idempotency.** `client_order_id` is mandatory and is stored in the IBKR `orderRef` field. It is reserved in Redis
  (`SET NX`) before the order is sent, so an order can't go out twice, even with concurrent requests or after a
  restart. A repeated request returns the existing order with HTTP 200 and `"duplicate": true`. The same id with
  different parameters is rejected with 409 `CLIENT_ORDER_ID_REUSED`. If the id is reserved but TWS doesn't know
  the order (eg. the facade crashed while sending it), the status is `Unknown` and the order is never re-sent: use a
  new `client_order_id`. A request rejected by a safety check (4xx/503) does not reserve the id.
- **Paper / live.** The account type is logged at connection: paper account ids start with `D` (`DU...`, `DF...`);
  if any of the managed accounts is live, the connection is treated as live. Orders on a live account are rejected
  with 403 `LIVE_TRADING_DISABLED` unless `IBKR_ALLOW_LIVE=true`; while the account type is unknown, orders are
  rejected with 503 `ACCOUNT_MODE_UNKNOWN`.
- **Market price.** Without a bid or ask not older than `IBKR_ORDER_MAX_QUOTE_AGE` the order is rejected with
  422 `MARKET_DATA_UNAVAILABLE` (the instrument is subscribed automatically).
- **Unknown contract.** 404 `CONTRACT_NOT_FOUND`.
- **No connection / Redis down.** 503 `TWS_NOT_CONNECTED` / `IDEMPOTENCY_STORE_UNAVAILABLE`, nothing is sent. Also 503
  `TWS_NO_CONNECTIVITY` while the gateway itself has lost its connection to the IB servers (TWS error 1100).

Order statuses are the IBKR ones (`PendingSubmit`, `PreSubmitted`, `Submitted`, `Filled`, `Cancelled`, `Inactive`,
...) plus `Rejected` (TWS rejected the order, see `error_code` / `error_message`) and `Unknown`, see the
[state diagram](#order-statuses).

The orders are kept in memory. After every (re)connection the facade requests the open orders of every API client,
the completed orders and the executions of the day, so `GET /orders` lists the orders of the day after a restart
too. `GET /orders?client_order_id=` returns a list of 0 or 1 element.

`DELETE /orders/{orderId}` requests the cancellation and returns 202 with the order (404 `ORDER_NOT_FOUND`, 409
`ORDER_NOT_ACTIVE` if the order is not active anymore).

### Authentication

With `IBKR_SECURITY_ENABLED=true` every request needs `Authorization: Bearer <token>`:

- read token: `GET` endpoints and `POST /price`
- write token: everything, including `POST /order` and `DELETE /orders/{orderId}`

Every other method than `GET` / `HEAD` needs the write token (except `POST /price`). A missing or invalid token is
401 `UNAUTHORIZED`, the read token on a write operation is 403 `INSUFFICIENT_SCOPE`.
`/actuator/health`, `/actuator/info` and the API docs (unless `IBKR_SECURITY_PUBLIC_DOCS=false`) are public.

## Observability

- JSON logs (`LOGGING_STRUCTURED_FORMAT_CONSOLE=ecs`, default in the image).
- The trace id of the caller is taken from the W3C `traceparent` header, or `X-Trace-Id`, or generated; it is in
  every log line of the request (`trace_id`) and returned in the `X-Trace-Id` response header.
- `/actuator/health` is DOWN while the TWS connection is not ready, the gateway has no connection to the IB servers
  (error 1100) or Redis is not reachable; the `tws` component shows the connection details (`ready`,
  `ib_server_connectivity`, `last_error`) and the account type (`account_mode`, masked `accounts`). `/actuator/health/liveness` and `/readiness` are available too.
- Optional OpenTelemetry: mount the [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/)
  and set `JAVA_TOOL_OPTIONS=-javaagent:...` (see the comments in `docker-compose.yml`).

## Market data in Redis

| Key | Type | Content |
|---|---|---|
| `stream:[conid]:[BID\|ASK\|LAST]` | TimeSeries | Prices of the subscribed instruments, labeled with `side`, `conid` and `symbol`, retention `REDIS_DEFAULT_RETENTION` |
| `contract:[conid]` | Hash | Cached contract and contract details (Spring Data Redis, `ContractRepository`) |
| `ibkr:order:client:[client_order_id]` | String | Order idempotency reservation (order id, time, parameters), expires after `IBKR_ORDER_IDEMPOTENCY_TTL` |

You can use the full power of Redis on the price data (compaction rules for OHLC, pub/sub, etc.), see
`TimeSeriesHandler`. Sizes, volume, daily statistics and option greeks are kept in memory only.

## Building and running without Docker

Requirements: JDK 21+ and Maven. The TWS API jar is vendored in [lib](lib/README.md), no manual step needed.

```bash
mvn package                      # build and unit tests
REDIS_IT=true REDIS_PORT=6379 mvn test -Dtest=ContractRepositoryRedisIT   # optional, needs a running Redis
java -jar target/ibkrfacade-1.0-SNAPSHOT.jar --ibkr.tws.port=4002 --spring.data.redis.host=localhost
```

You need a running TWS or IB Gateway with the API enabled
([initial setup](https://interactivebrokers.github.io/tws-api/initial_setup.html)) and a Redis with RedisTimeSeries.

## Trading strategy automation

The `strategy` package contains two samples:

- `SampleSaver` subscribes to SPY, so its prices are streamed into Redis.
- `TrendTradingStrategy` watches the price of Apple in Redis looking for a signal and places orders through the same
  safety checks as the REST API (`OrderService`).

The samples are not loaded unless `IBKR_STRATEGIES_ENABLED=true`, and even then the trading methods are not
scheduled (their `@Scheduled` annotations are commented out).

**Important: This is not a real strategy. Don't even think about using it in real conditions!**

## License

Copyright (C) 2022-2026 Mihaly Medovarszki

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later
version. See [LICENSE](LICENSE).

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. This also applies to trading: use it at your own
risk, any order it places is your responsibility.

The bundled TWS API is released by Interactive Brokers under the GNU GPL v3 from version 10.49
(see [lib/README.md](lib/README.md)). Distributing the application (eg. the Docker image or the packaged jar) means
distributing a combined work under the GPL v3, together with its complete corresponding source code.
