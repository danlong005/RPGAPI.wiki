## Status codes
These statuses have constants, and are sent with their reason phrase. Any
other status is sent with an empty one, which clients accept.

| Constant | Status |
| --- | --- |
| `HTTP_OK` | 200 OK |
| `HTTP_CREATED` | 201 Created |
| `HTTP_ACCEPTED` | 202 Accepted |
| `HTTP_NO_CONTENT` | 204 No Content |
| `HTTP_PARTIAL_CONTENT` | 206 Partial Content |
| `HTTP_MOVED_PERMANENTLY` | 301 Moved Permanently |
| `HTTP_FOUND` | 302 Found |
| `HTTP_NOT_MODIFIED` | 304 Not Modified |
| `HTTP_BAD_REQUEST` | 400 Bad Request |
| `HTTP_UNAUTHORIZED` | 401 Unauthorized |
| `HTTP_FORBIDDEN` | 403 Forbidden |
| `HTTP_NOT_FOUND` | 404 Not Found |
| `HTTP_REQUEST_TIMEOUT` | 408 Request Timeout |
| `HTTP_CONTENT_TOO_LARGE` | 413 Content Too Large |
| `HTTP_RANGE_NOT_SATISFIABLE` | 416 Range Not Satisfiable |
| `HTTP_HEADERS_TOO_LARGE` | 431 Request Header Fields Too Large |
| `HTTP_INTERNAL_SERVER` | 500 Internal Server Error |
| `HTTP_NOT_IMPLEMENTED` | 501 Not Implemented |

## Methods
`HTTP_GET`, `HTTP_POST`, `HTTP_PUT`, `HTTP_PATCH`, `HTTP_DELETE`,
`HTTP_HEAD` and `HTTP_OPTIONS`, for [RPGAPI_setRoute](Application#rpgapi_setroute) and
for comparing with `request.method`.

## Log levels
For [RPGAPI_setLogLevel](Application#rpgapi_setloglevel); each also logs the levels
above it. See [logging](Guides#logging) for what each logs.

| Constant | |
| --- | --- |
| `RPGAPI_LOG_OFF` | nothing (the default) |
| `RPGAPI_LOG_ERROR` | failures |
| `RPGAPI_LOG_WARN` | and refused requests and clients that time out |
| `RPGAPI_LOG_INFO` | and a line per request |
| `RPGAPI_LOG_DEBUG` | and everything RPGAPI does |

## RPGAPI_Error
What went wrong, for an [error handler](Application#rpgapi_seterrorhandler).

| Field | |
| --- | --- |
| `status` (`int(10:0)`) | the status RPGAPI answers with unless the handler sets another: 500, or 400, 408, 413, 431 or 501 for a request or body that was refused |
| `message_id` (`char(7)`) | the escape message that ended the procedure, such as `MCH1211`; blank for a request refused before any procedure ran |
| `message_text` (`varchar(400)`) | its text; for a refused request, the status's reason phrase, such as `Content Too Large` |

## Other constants
| Constant | |
| --- | --- |
| `RPGAPI_GLOBAL_MIDDLEWARE` | `'*'`: middleware for every request |
| `RPGAPI_DEFAULT_CSP` | the Content-Security-Policy [RPGAPI_setSecurityHeaders](Application#rpgapi_setsecurityheaders) sends when it is given none: helmet's default, `default-src 'self'` and the rest |
| `RPGAPI_CR`, `RPGAPI_LF`, `RPGAPI_CRLF` | carriage return and line feed in EBCDIC |

## Internal data structures
Parts of the ones above, which apps do not usually need:

```rpgle
dcl-ds RPGAPI_header_ds qualified template;   // request.headers, response.headers
   name char(50);
   value varchar(1024);
end-ds;

dcl-ds RPGAPI_param_ds qualified template;    // request.params, request.query_params
   name char(50);
   value varchar(1024);
end-ds;

dcl-ds RPGAPI_route_ds qualified template;    // app.routes, app.middlewares
   method char(10);
   url varchar(32000);
   procedure pointer(*proc);
end-ds;

dcl-ds RPGAPI_static_ds qualified template;   // app.statics
   url varchar(1000);
   directory varchar(1024);
end-ds;
```

The procedures RPGAPI uses internally are declared in `rpgapi_int_h.rpgle`,
for RPGAPI itself and its unit tests; apps do not include it.
