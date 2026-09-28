## RPGAPI_App
The app: its routes, middleware and settings. Declare one, `clear` it, and
pass it to the procedures below. A setting left at 0 or blank gets its
default when `RPGAPI_start` runs. Set them with the procedures, which check
the values, before `RPGAPI_start`.

| Field | Set with | Default |
| --- | --- | --- |
| `port` | `app.port = 8080`, or [RPGAPI_start](#rpgapi_start)`(app : 8080)` | 3000 |
| `jobs` | `app.jobs = 4`, or `RPGAPI_start(app : 8080 : 4)` | 1 |
| `log_level` | [RPGAPI_setLogLevel](#rpgapi_setloglevel) | off |
| `max_request_size` | [RPGAPI_setMaxRequestSize](#rpgapi_setmaxrequestsize) | 1MB |
| `max_upload_size` | [RPGAPI_setMaxUploadSize](#rpgapi_setmaxuploadsize) | 0, off |
| `read_timeout`, `write_timeout` | [RPGAPI_setTimeouts](#rpgapi_settimeouts) | 30, 30 seconds |
| `tls_application_id`, `tls_keystore`, `tls_password`, `tls_label` | [RPGAPI_setTlsApplication](#rpgapi_settlsapplication), [RPGAPI_setTlsKeystore](#rpgapi_settlskeystore) | plain HTTP |
| `cors_origins`, `cors_credentials`, `cors_max_age`, `cors_allow_headers`, `cors_expose_headers` | [RPGAPI_setCors](#rpgapi_setcors) and the fields | no CORS |
| `keepalive_timeout`, `keepalive_requests` | [RPGAPI_setKeepAlive](#rpgapi_setkeepalive) | 5 seconds, 100 requests |
| `not_found_handler`, `error_handler` | [RPGAPI_setNotFound](#rpgapi_setnotfound), [RPGAPI_setErrorHandler](#rpgapi_seterrorhandler) | plain 404 and 500 |
| `trusted_proxies` | [RPGAPI_setTrustedProxies](#rpgapi_settrustedproxies) | none |
| `route_prefix` | [RPGAPI_setPrefix](#rpgapi_setprefix) | none |
| `statics` | [RPGAPI_serveStatic](#rpgapi_servestatic) (up to 20) | none |
| `security_headers`, `content_security_policy` | [RPGAPI_setSecurityHeaders](#rpgapi_setsecurityheaders) | off |
| `compression`, `compression_threshold` | [RPGAPI_setCompression](#rpgapi_setcompression) | off; 1024 bytes |
| `views_directory`, `views_library` | [RPGAPI_setViews](#rpgapi_setviews) | the job's current directory; the app's library |
| `views_layout` | [RPGAPI_setLayout](#rpgapi_setlayout) | none |
| `routes`, `middlewares` | the route procedures and [RPGAPI_setMiddleware](#rpgapi_setmiddleware) | up to 250 routes, 100 middleware |
| `socket_descriptor`, `return_socket_descriptor` | RPGAPI | |

A setter given a value it does not accept ends your program with escape
message `CPF9898` saying why. Every job serving the app (see
[several jobs](Guides#several-jobs)) runs your program, and so gets the same
settings.

<details><summary>The declaration</summary>

```rpgle
dcl-ds RPGAPI_App qualified template;
   port int(10:0);
   socket_descriptor int(10:0);
   return_socket_descriptor int(10:0);
   routes likeds(RPGAPI_route_ds) dim(250);
   middlewares likeds(RPGAPI_route_ds) dim(100);
   jobs int(10:0);
   log_level int(10:0);
   max_request_size int(10:0);
   max_upload_size int(10:0);
   read_timeout int(10:0);
   write_timeout int(10:0);
   tls_application_id varchar(100);
   tls_keystore varchar(1024);
   tls_password varchar(128);
   tls_label varchar(128);
   cors_origins varchar(2000);
   cors_credentials ind;
   cors_max_age int(10:0);
   cors_allow_headers varchar(1000);
   cors_expose_headers varchar(1000);
   keepalive_timeout int(10:0);
   keepalive_requests int(10:0);
   not_found_handler pointer(*proc);
   error_handler pointer(*proc);
   trusted_proxies varchar(1000);
   route_prefix varchar(1000);
   statics likeds(RPGAPI_static_ds) dim(20);
   security_headers ind;
   content_security_policy varchar(2000);
   compression ind;
   compression_threshold int(10:0);
   views_directory varchar(1024);
   views_library char(10);
   views_layout varchar(1024);
end-ds;
```
</details>

## RPGAPI_start
```rpgle
RPGAPI_start(app : port? : jobs?)
```
Opens the port and serves requests until the job ends or
[RPGAPI_shutdown](#rpgapi_shutdown) is called.

| Parameter | Type | |
| --- | --- | --- |
| `app` | `RPGAPI_App` | the app |
| `port` | `int(10:0)` | the port; `app.port`, or 3000, when left out |
| `jobs` | `int(10:0)` | how many jobs serve the port; `app.jobs`, or 1. See [several jobs](Guides#several-jobs) |

```rpgle
RPGAPI_start(app);                 // app.port, or 3000
RPGAPI_start(app : 8080);
RPGAPI_start(app : 8080 : 4);      // 4 jobs
```

When the server cannot listen on the port, such as when another job is
already using it, `RPGAPI_start` ends with escape message `CPF9898` naming the
failed call and the reason, for example
`bind() failed for port 3000: Address already in use. (errno 3420).` Monitor
for it if your program should handle this itself. With HTTPS, it also ends
with an escape message when TLS cannot be set up. When the server stops,
`RPGAPI_start` returns and your program goes on after it.

## RPGAPI_shutdown
```rpgle
RPGAPI_shutdown()
```
Stops the server from the app itself, such as from an admin route or at a
cutoff time. Call it in a route or middleware. It works as a controlled
`ENDJOB` does, in every job serving the app, whichever took the request: each
finishes the request it is on and takes no more. The request that called it
is answered first, with `Connection: close`. Then `RPGAPI_start` returns, in
the job you started once all of its jobs have ended.

```rpgle
dcl-proc stopServer;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
   end-pi;

   RPGAPI_shutdown();
   return RPGAPI_setResponse(request : HTTP_ACCEPTED);
end-proc;
```

Guard such a route, for example with middleware that checks credentials:
anyone who can call it can stop the server. See also
[stopping the server](Guides#stopping-the-server).

## RPGAPI_get, RPGAPI_post, RPGAPI_put, RPGAPI_patch, RPGAPI_delete
```rpgle
RPGAPI_get(app : url : %paddr(procedure))
RPGAPI_post(app : url : %paddr(procedure))
RPGAPI_put(app : url : %paddr(procedure))
RPGAPI_patch(app : url : %paddr(procedure))
RPGAPI_delete(app : url : %paddr(procedure))
```
Adds a route for that method: requests for the path are handed to the
[route procedure](Home#a-route-procedure).

| Parameter | Type | |
| --- | --- | --- |
| `app` | `RPGAPI_App` | the app |
| `url` | `varchar(32000)` | the path, with `{name}` segments for params and `*` for any segment |
| `procedure` | `pointer(*proc)` | the route procedure |

```rpgle
RPGAPI_get(app : '/api/v1/memberships/{id}' : %paddr(MBR_show));
RPGAPI_post(app : '/api/v1/memberships' : %paddr(MBR_create));
```
A `{name}` segment is read with [RPGAPI_getParam](Request#rpgapi_getparam). A `GET`
route also answers `HEAD`. How paths match, and in which order routes are
tried: [routing rules](Guides#routing-rules).

## RPGAPI_setRoute
```rpgle
RPGAPI_setRoute(app : method : url : %paddr(procedure))
```
Adds a route for any method, such as one the procedures above do not cover.
`method` (`char(10)`) is compared as it is sent, so give it in upper case; see
[methods](Constants-and-other-data-structures#methods) for the constants.

```rpgle
RPGAPI_setRoute(app : HTTP_PUT : '/api/users/{id}' : %paddr(USR_update));
RPGAPI_setRoute(app : HTTP_OPTIONS : '/api/users' : %paddr(USR_options));
```

## RPGAPI_setPrefix
```rpgle
RPGAPI_setPrefix(app : prefix)
```
Puts `prefix` (`varchar(1000)`) in front of the path of every route and
middleware added after it, until the next `RPGAPI_setPrefix`: a group of
routes, such as an API version. `''` ends the group.

```rpgle
RPGAPI_setPrefix(app : '/api/v1');
RPGAPI_setMiddleware(app : '*' : %paddr(needKey));   // /api/v1 and below only
RPGAPI_get(app : '/notes' : %paddr(listNotes));       // GET /api/v1/notes
RPGAPI_get(app : '/notes/{id}' : %paddr(getNote));    // GET /api/v1/notes/{id}
RPGAPI_get(app : '/' : %paddr(apiInfo));              // GET /api/v1

RPGAPI_setPrefix(app : '/shops/{shop}');
RPGAPI_get(app : '/orders' : %paddr(shopOrders));     // RPGAPI_getParam(request : 'shop')

RPGAPI_setPrefix(app : '');
RPGAPI_get(app : '/status' : %paddr(status));         // GET /status, no key needed
```

In a group, middleware for `'*'` is for the group's paths only (the prefix
and everything below it), so a check such as an API key covers the group and
nothing else. A prefix can have `{params}`, and a missing `/` in front of the
prefix or a path, or a `/` at the end of the prefix, is added or dropped.
Groups do not nest: each `RPGAPI_setPrefix` replaces the last. The prefix is
kept in `app.route_prefix`, and [RPGAPI_serveStatic](#rpgapi_servestatic)
follows it too.

## RPGAPI_setMiddleware
```rpgle
RPGAPI_setMiddleware(app : url : %paddr(procedure))
```
Adds [middleware](Home#a-middleware-procedure) for a path and every path below it,
or for all requests with `'*'` (`RPGAPI_GLOBAL_MIDDLEWARE`).

```rpgle
RPGAPI_setMiddleware(app : '*' : %paddr(logRequest));                 // every request
RPGAPI_setMiddleware(app : '/api/v1/memberships' : %paddr(checkAuth));
```
The second runs for `/api/v1/memberships` and `/api/v1/memberships/5`, but not
for `/api/v1/membershipsX` or `/x/api/v1/memberships`. `{name}` and `*`
segments work as in routes.

Every middleware that matches runs once per request, in the order it was
added, before the route, and also when no route matches. One that returns
`*off` ends the request with the response it set. An app can have up to 100.

## RPGAPI_serveStatic
```rpgle
RPGAPI_serveStatic(app : url : directory)
```
Serves the files of an IFS directory (`varchar(1024)`) below a path
(`varchar(1000)`), such as a web page with its styles, scripts and images, the
way `express.static` does.

```rpgle
RPGAPI_serveStatic(app : '/web' : '/www/myapp');
```
`GET /web/css/app.css` then sends `/www/myapp/css/app.css`, and `/web/` sends
`/www/myapp/index.html`. The directory has to exist: `RPGAPI_serveStatic` ends
your program with `CPF9898` when it does not. An app can serve up to 20
directories. What is served and how:
[files and directories](Guides#files-and-directories).

## RPGAPI_setNotFound
```rpgle
RPGAPI_setNotFound(app : %paddr(procedure))
```
Answers requests no route matches with a [route procedure](Home#a-route-procedure)
of yours, such as a JSON error, instead of a plain `404`. A status left at 0 is
sent as 404. See [not found and errors](Guides#not-found-and-errors).

## RPGAPI_setErrorHandler
```rpgle
RPGAPI_setErrorHandler(app : %paddr(procedure))
```
Answers requests that fail, or that RPGAPI refused, with a procedure of yours
instead of a plain `500` (or 400, 408, 413, 431, 501). The procedure gets the
request and an [RPGAPI_Error](Constants-and-other-data-structures#rpgapi_error), and returns the response:

```rpgle
dcl-proc failed;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
      error likeds(RPGAPI_Error) const;
   end-pi;
   dcl-ds response likeds(RPGAPI_Response) inz;

   response.status = error.status;
   RPGAPI_setHeader(response : 'Content-Type' : 'application/json');
   response.body = '{"error":"' + %char(error.status) + '"}';
   return response;
end-proc;
```
When it is called: [not found and errors](Guides#not-found-and-errors).

## RPGAPI_setLogLevel
```rpgle
RPGAPI_setLogLevel(app : level)
```
How much RPGAPI logs to the job log: one of the [log levels](Constants-and-other-data-structures#log-levels)
(`int(10:0)`). Off by default. See [logging](Guides#logging).

```rpgle
RPGAPI_setLogLevel(app : RPGAPI_LOG_INFO);   // a line per request
```

## RPGAPI_setMaxRequestSize
```rpgle
RPGAPI_setMaxRequestSize(app : bytes)
```
The largest request body read into memory before your procedure is called:
1MB by default, up to 16,000,000 bytes. A larger body is refused with 413,
unless [RPGAPI_setMaxUploadSize](#rpgapi_setmaxuploadsize) allows it.

```rpgle
RPGAPI_setMaxRequestSize(app : 5000000);
```

## RPGAPI_setMaxUploadSize
```rpgle
RPGAPI_setMaxUploadSize(app : bytes)
```
Allows bodies over the request size limit, up to this larger one (at most
2GB); 0, the default, is off. Such a body is not read into memory: your
procedure reads it from the connection, or saves it with
[RPGAPI_saveBody](Request#rpgapi_savebody). See
[request bodies and uploads](Guides#request-bodies-and-uploads).

```rpgle
RPGAPI_setMaxUploadSize(app : 500000000);   // 500MB
```

## RPGAPI_setTimeouts
```rpgle
RPGAPI_setTimeouts(app : readSeconds : writeSeconds)
```
How long a client has to send its whole request (the read timeout), and how
long it may take none of a response (the write timeout). Both are 30 seconds
by default, and have to be at least 1. See
[keep-alive and timeouts](Guides#keep-alive-and-timeouts).

```rpgle
RPGAPI_setTimeouts(app : 20 : 60);
```

## RPGAPI_setKeepAlive
```rpgle
RPGAPI_setKeepAlive(app : seconds : maxRequests?)
```
How long a connection stays open after a response for the client's next
request (5 seconds by default), and how many requests one connection may send
(100). `0` seconds turns keep-alive off.

```rpgle
RPGAPI_setKeepAlive(app : 15 : 1000);
RPGAPI_setKeepAlive(app : 0);          // close after each response
```
See [keep-alive and timeouts](Guides#keep-alive-and-timeouts).

## RPGAPI_setCors
```rpgle
RPGAPI_setCors(app : origins)
```
Allows pages on other origins to call the app: origins (`varchar(2000)`)
separated by spaces or commas, or `'*'` for any. The other `cors_` fields of
[RPGAPI_App](#rpgapi_app) fine-tune it.

```rpgle
RPGAPI_setCors(app : 'https://app.example.com https://admin.example.com');
app.cors_credentials = *on;          // let the browser send cookies along
app.cors_max_age = 600;              // cache preflight answers 10 minutes
app.cors_expose_headers = 'X-Total'; // headers scripts may read
```
See [CORS](Guides#cors).

## RPGAPI_setSecurityHeaders
```rpgle
RPGAPI_setSecurityHeaders(app : policy?)
```
Adds the browser protection headers Express apps get from `helmet` to every
response. `policy` (`varchar(2000)`) is the `Content-Security-Policy`:
`RPGAPI_DEFAULT_CSP` when left out, `''` for none.

```rpgle
RPGAPI_setSecurityHeaders(app);
RPGAPI_setSecurityHeaders(app : 'default-src ''self''; script-src ''self'' https://cdn.example.com');
```
The headers, and how a route overrides them:
[security headers](Guides#security-headers).

## RPGAPI_setCompression
```rpgle
RPGAPI_setCompression(app : minBytes?)
```
Gzips text and JSON responses for clients that accept it, as Express's
`compression` middleware does: bodies of `minBytes` (1024 when left out) and
more, and every streamed response of unknown length.

```rpgle
RPGAPI_setCompression(app);
RPGAPI_setCompression(app : 10000);
```
Which responses are gzipped, and how: [compression](Guides#compression).

## RPGAPI_setTrustedProxies
```rpgle
RPGAPI_setTrustedProxies(app : addresses)
```
The proxies in front of the app (`varchar(1000)`, separated by spaces or
commas, or `'*'`), whose `X-Forwarded-For` header gives
`request.remote_ip` the client's address.

```rpgle
RPGAPI_setTrustedProxies(app : '10.0.0.5 10.0.0.6');
```
See [client address](Guides#client-address).

## RPGAPI_setTlsApplication
```rpgle
RPGAPI_setTlsApplication(app : applicationId)
```
Serves HTTPS with the certificate assigned to a DCM application ID
(`varchar(100)`). See [HTTPS](Guides#https).

```rpgle
RPGAPI_setTlsApplication(app : 'MYCO_RPGAPI_ORDERS');
RPGAPI_start(app : 8443);
```

## RPGAPI_setTlsKeystore
```rpgle
RPGAPI_setTlsKeystore(app : path : password : label?)
```
Serves HTTPS with a certificate from a certificate store file (`path`,
`varchar(1024)`), opened with `password` (`varchar(128)`); `label`
(`varchar(128)`) picks the certificate, the store's default when left out.
See [HTTPS](Guides#https).

## RPGAPI_setViews
```rpgle
RPGAPI_setViews(app : directory : library?)
```
Where [views](Views) are: the directory (`varchar(1024)`) template paths and
copybooks are relative to (the job's current directory when not set), and
the library (`char(10)`) their compiled programs go into (the library of the
app's program when left out).

```rpgle
RPGAPI_setViews(app : '/home/me/myapp/views');
RPGAPI_setViews(app : '/home/me/myapp/views' : 'MYVIEWS');
```

## RPGAPI_setLayout
```rpgle
RPGAPI_setLayout(app : template)
```
The [layout](Views#layouts) every view rendered with
[RPGAPI_render](Response#rpgapi_render) is written into: a template (`varchar(1024)`)
that writes the page around the view, such as its head, navigation and
footer. `''` for none, the default. A view picks another, or none, with
`<%@ layout('...') %>`.

```rpgle
RPGAPI_setLayout(app : 'layout.erpg');
```
