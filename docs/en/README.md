<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# http

**HTTP/1.1 and HTTP/2 clients and servers, and WebSocket**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The parts of a web service, from the protocol parser to the router. The same service function answers HTTP/1.1 and HTTP/2, over plain connections or TLS 1.3.

## Features

- Servers: a simple sequential server and an event-driven one for many connections
- A client with TLS
- Routing with parameters, including tables built at compile time
- JSON, forms, multipart bodies, cookies and query parameters
- WebSocket for servers and clients (RFC 6455)
- Protection on by default: limits on header, body and connection counts, and timeouts for slow clients
- Graceful shutdown on request or on a stop signal

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add http
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `http.server` | `ويب.خادم` | Running a server, and its settings |
| `http.client` | `ويب.عميل` | Sending requests |
| `http.router` | `ويب.موجه` | Matching requests to handlers |
| `http.route_table` | `ويب.جدول_المسارات` | Route tables built at compile time |
| `http.model` | `ويب.نموذج` | Requests, responses and services |
| `http.body` | `ويب.جسم` | Request bodies and ready-made responses |
| `http.headers` | `ويب.ترويسات` | Reading and changing headers |
| `http.query` | `ويب.استعلام` | Query parameters |
| `http.cookies` | `ويب.كعكات` | Cookies |
| `http.multipart` | `ويب.متعدد_الأجزاء` | Multipart form data |
| `http.media_type` | `ويب.نوع_الوسائط` | The Content-Type header |
| `http.locale` | `ويب.لغة_الطلب` | The reader's languages, from the request |
| `http.limits` | `ويب.حدود` | Size limits and errors |
| `http.deadline` | `ويب.مهلة` | Request deadlines and cancellation |
| `http.shutdown` | `ويب.إيقاف` | Graceful shutdown |
| `http.websocket` | `ويب.مقبس_ويب` | WebSocket connections |
| `http.websocket_frame` | `ويب.إطار_مقبس_ويب` | The WebSocket frame format |
| `http.transport` | `ويب.ناقل` | Plain and TLS connections as one type |
| `http.handover` | `ويب.تسليم` | Passing a connection to the program |
| `http.http1.connection` | `ويب.ويب1.اتصال` | HTTP/1.1 connections and their state |
| `http.http1.request_parser` | `ويب.ويب1.محلل_الطلب` | Parsing requests |
| `http.http1.request_writer` | `ويب.ويب1.كاتب_الطلب` | Writing requests |
| `http.http1.response_parser` | `ويب.ويب1.محلل_الاستجابة` | Parsing responses |
| `http.http1.response_writer` | `ويب.ويب1.كاتب_الاستجابة` | Writing responses |
| `http.http1.views` | `ويب.ويب1.عروض` | Reading a request without copying it |
| `http.http1.chunked` | `ويب.ويب1.مجزأ` | Bodies sent in chunks |
| `http.http1.common` | `ويب.ويب1.مشترك` | Definitions shared by the modules above |
| `http.http2.client` | `ويب.ويب2.عميل` | The HTTP/2 client |
| `http.http2.server` | `ويب.ويب2.خادم` | The HTTP/2 server |
| `http.http2.connection` | `ويب.ويب2.اتصال` | HTTP/2 connections and streams (RFC 9113) |
| `http.http2.frame` | `ويب.ويب2.إطار` | The HTTP/2 frame format |
| `http.http2.hpack` | `ويب.ويب2.إتش_باك` | Header compression (RFC 7541) |
| `http.http2.common` | `ويب.ويب2.مشترك` | Definitions shared by the modules above |

## Notes

- The client does not follow redirects.
- Request and response bodies are held in memory; the default request body limit is 8 MiB.
- HTTP/3 is not supported.

## Dependencies

Installed automatically: [async](https://github.com/supax0/async), [cancellation](https://github.com/supax0/cancellation), [crypto](https://github.com/supax0/crypto), [data_encoding](https://github.com/supax0/data_encoding), [datetime](https://github.com/supax0/datetime), [json](https://github.com/supax0/json), [poll](https://github.com/supax0/poll), [signal](https://github.com/supax0/signal), [tls](https://github.com/supax0/tls), [uri](https://github.com/supax0/uri)

## License

[MIT](../../LICENSE)
