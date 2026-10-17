## Routing rules
- A route has to match the whole path, one `/` segment at a time.
  `/api/users` matches `/api/users` and `/api/users/`, but not `/api/users/1`
  or `/x/api/users`. A `{name}` segment matches any one segment and captures
  it as a param, and `*` matches any one segment without capturing it.
- Routes are tried in the order they were added, and the first that matches
  handles the request. Since a route matches the whole path, order only
  matters when two routes match the same one, such as a fixed segment and a
  param in the same place: add the fixed one first.
  ```rpgle
  RPGAPI_get(app : '/api/v1/memberships/new' : %paddr(MBR_new));
  RPGAPI_get(app : '/api/v1/memberships/{id}' : %paddr(MBR_show));
  RPGAPI_get(app : '/api/v1/memberships' : %paddr(MBR_index));
  ```
- Middleware runs first, then [static files](Application#rpgapi_servestatic) for GET and
  HEAD, then the routes. A request that matches no route gets `404 Not Found`
  (see [not found and errors](#not-found-and-errors)).
- An app can have up to 250 routes and 100 middleware; adding one more ends
  your program with escape message `CPF9898` saying so, instead of the route
  never answering.
- A `HEAD` request is answered by the `GET` route for its path (unless you add
  a `HEAD` route), with the same status and headers, including the
  `Content-Length` the body would have, but without the body. Your procedure
  runs as for `GET`, and sees `request.method = 'HEAD'`. Streamed responses
  and `RPGAPI_sendFile` send only their headers too.
- An `OPTIONS` request for a path that has routes, but no `OPTIONS` route of
  its own, is answered with `204` and an `Allow` header listing their
  methods, such as `GET, HEAD, POST, OPTIONS`. It goes through middleware
  first.

## Several jobs
By default one job handles one request at a time. Pass the number of jobs to
serve with as a third parameter:
```rpgle
RPGAPI_start(app : 3000 : 4);
```
The job that calls `RPGAPI_start` opens the port and starts 3 more jobs, each
running the program this job was started with (the first program on the call
stack outside `QSYS`, e.g. `MYAPP` for `SBMJOB CMD(CALL MYAPP)`). Each of them
registers its routes and serves the same port, and every connection goes to
one of the jobs that is free. Keep in mind that:
- the program is started again without parameters, so it must not need any,
  and whatever it does before `RPGAPI_start` it does in every job
- the jobs have the same name and library list as the one you started
- to stop the server, end the job you started, or call
  [RPGAPI_shutdown](Application#rpgapi_shutdown). The others end with it, each once it
  has finished the request it is on, and the job you started waits for them
- a job that ends while the server runs (it failed, or someone ended it) is
  replaced by the job you started, once that job is between requests, and
  logged at WARN. At most 5 are replaced a minute, so a job that keeps failing
  does not keep the server busy starting it
- each job has its own memory: data a program keeps between requests, such
  as an array, is per job

## Stopping the server
`ENDJOB` ends a job controlled by default (`OPTION(*CNTRLD) DELAY(30)`), and
so does `ENDSBS *CNTRLD`. RPGAPI then takes no new requests and lets the ones
in progress finish before the job ends, within the delay. An idle kept-open
connection is closed. `ENDJOB OPTION(*IMMED)` stops at once, cutting off
requests in progress.

```
ENDJOB JOB(MYAPP)                        // finish the requests in progress
ENDJOB JOB(MYAPP) OPTION(*IMMED)         // stop now
```
From the app itself, call [RPGAPI_shutdown](Application#rpgapi_shutdown).

## HTTPS
Call one of these before `RPGAPI_start` to serve HTTPS instead of HTTP:
```rpgle
RPGAPI_setTlsApplication(app : 'MYCO_RPGAPI_ORDERS');   // DCM application ID
RPGAPI_setTlsKeystore(app : path : password : label);   // or a certificate store
RPGAPI_start(app : 8443);
```
Everything else works the same over HTTPS. The certificate has to be set up
in Digital Certificate Manager first; the README's HTTPS (TLS) section has
the steps and the error messages. Each job sets up TLS when it starts, and
`RPGAPI_start` ends with an escape message if it cannot. A client has 30
seconds to complete its TLS handshake; one that fails it is disconnected.

## Keep-alive and timeouts
A connection stays open after a response, so the client can send its next
request without connecting again, as browsers and HTTP client libraries do.
Responses say `Connection: keep-alive` and `Keep-Alive: timeout=5`.

- It is kept 5 seconds for the next request, for up to 100 requests;
  [RPGAPI_setKeepAlive](Application#rpgapi_setkeepalive) changes that, or turns it off.
- Each job serves one connection at a time, so a job waiting on an idle kept
  connection closes it when a new connection is waiting: keep-alive does not
  keep other clients waiting. A connection is only closed like this once it
  has been quiet for 250ms after its response, so a client sending its next
  request right away is answered, not cut off. A new client therefore waits
  at most 250ms for an idle connection's job, and a busy connection keeps its
  job until its request limit. Clients open a new connection when they find
  theirs closed.
- The connection is closed instead after a request the client sent with
  `Connection: close` (or HTTP/1.0 without `Connection: keep-alive`), a
  refused request (413, 431, ...), a request body your procedure did not read
  to the end, and a streamed response to an HTTP/1.0 client.
- Requests a client sends one after the other without waiting (pipelining)
  are answered in order.

A client has 30 seconds (the read timeout, see
[RPGAPI_setTimeouts](Application#rpgapi_settimeouts)) to send its whole request. If it
has not by then, or it closes the connection before the headers are complete,
the connection is closed without a response and the next one is accepted.

Likewise, a client that takes none of a response for 30 seconds (the write
timeout), for example one that stopped reading a large download, is given up
on and its connection closed. From then on `RPGAPI_write` and
`RPGAPI_writeBytes` do nothing, so a procedure writing rows still runs to its
end and can close what it opened.

## CORS
A page from another origin (scheme, host and port), such as a front end on
`https://app.example.com` calling the API on `https://api.example.com`, may
only use the API's responses when the API allows that origin. Name the
origins with [RPGAPI_setCors](Application#rpgapi_setcors), and set the other fields as
needed:

| Field | Default | |
| --- | --- | --- |
| `cors_origins` | blank: no CORS | origins, separated by spaces or commas, or `*` for any |
| `cors_credentials` | `*off` | send `Access-Control-Allow-Credentials: true` |
| `cors_max_age` | 0: not sent | seconds a browser may cache a preflight answer |
| `cors_allow_headers` | blank: the ones asked for | request headers allowed in preflight answers |
| `cors_expose_headers` | blank | response headers scripts may read |

- A request from an allowed origin gets `Access-Control-Allow-Origin` with its
  origin (or `*` when any origin is allowed without credentials), with
  `Vary: Origin`, on every response, errors included. Other origins get no
  CORS headers, so the browser keeps the response from the page.
- A preflight (an `OPTIONS` request with `Origin` and
  `Access-Control-Request-Method`) is answered with `204` before any
  middleware runs, since browsers never send credentials with it: an auth
  middleware would refuse it. It lists the methods of the routes for the path
  in `Access-Control-Allow-Methods`.
- Headers you set yourself, such as `Access-Control-Allow-Origin`, are left as
  you set them.

## Security headers
Browsers have protections they only turn on when a response asks for them:
not guessing a file's type, not letting other sites show the page in a frame,
not sending the page's address along with links, and more. After
[RPGAPI_setSecurityHeaders](Application#rpgapi_setsecurityheaders), every response
(routes, 404s, errors, static files, streamed responses) has them:

| Header | Value |
| --- | --- |
| `Content-Security-Policy` | helmet's default, `RPGAPI_DEFAULT_CSP`: `default-src 'self'` and the rest |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `Cross-Origin-Resource-Policy` | `same-origin` |
| `Origin-Agent-Cluster` | `?1` |
| `Referrer-Policy` | `no-referrer` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains`, only with HTTPS |
| `X-Content-Type-Options` | `nosniff` |
| `X-DNS-Prefetch-Control` | `off` |
| `X-Download-Options` | `noopen` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Permitted-Cross-Domain-Policies` | `none` |
| `X-XSS-Protection` | `0` |

The Content-Security-Policy only lets a page load scripts, styles and images
from its own site. That is right for an API and for most pages, but blocks a
page with inline `<script>` or scripts from another site: pass your own
policy, or `''` for none.

A header a procedure sets itself is sent instead of RPGAPI's, so one route
can have its own policy or `X-Frame-Options`. `Cross-Origin-Resource-Policy:
same-origin` does not stop other sites from calling the API through CORS, but
it does stop them from embedding its responses as images or scripts; a route
that serves those to other sites sets `Cross-Origin-Resource-Policy:
cross-origin`. The settings are the app's `security_headers` and
`content_security_policy` fields.

## Compression
After [RPGAPI_setCompression](Application#rpgapi_setcompression), a response is gzipped
when:
- the request's `Accept-Encoding` allows gzip (`gzip`, `x-gzip` or `*`, and
  not with `q=0`). Browsers, curl with `--compressed`, and most HTTP clients
  send one
- its `Content-Type` is text: `text/...`, JSON, JavaScript, XML, SVG, or a
  type ending in `+json` or `+xml`. Images, PDFs and zip files are already
  compressed and are sent as they are, as is a response with no
  `Content-Type`
- its body is at least the threshold. A streamed response of unknown length
  is always gzipped
- your procedure did not set a `Content-Encoding` of its own or
  `Cache-Control: no-transform`, and it is not a 204 or 304

JSON and text usually shrink to a fifth or less, which matters for large
responses on slow connections. A gzipped response has `Content-Encoding:
gzip`, and every response with a text type has `Vary: Accept-Encoding` so
that caches keep a copy for each kind of client (unless your procedure sets
its own `Vary`). Nothing changes in your procedures:
- a body in `response.body` is gzipped in one piece, with its gzipped length
  as `Content-Length`
- a streamed response is gzipped as it is written and sent in chunks, also
  when `RPGAPI_beginResponse` was given its length (HTTP/1.0 clients get it
  up to the connection's close). The pieces come out as zlib fills them, not
  after each `RPGAPI_write`
- `RPGAPI_sendFile` and `RPGAPI_serveStatic` gzip text files, without
  `Accept-Ranges` and without answering a `Range`: the whole file is sent.
  `304`s work as before

RPGAPI uses zlib, built as an ILE service program from zlib's `os400` port
(`ZLIB/ZLIB` by default; see Installing zlib in the README). IBM i does not
come with one. The service program is bound to it when it is built.

## Client address
`request.remote_ip` is the client's IP address, as Express's `req.ip`, for
logging, limits or allowing only some addresses. `request.connection_ip` is
the address the connection came from. Without a proxy in front of the app,
they are the same.

Behind a proxy, such as nginx, IBM HTTP Server or a load balancer, every
connection comes from the proxy, and the proxy passes the client's address in
the `X-Forwarded-For` header. List the proxies' addresses with
[RPGAPI_setTrustedProxies](Application#rpgapi_settrustedproxies), so that RPGAPI uses
it:
- Only a request whose connection comes from one of them gets `remote_ip`
  from `X-Forwarded-For`; anyone else could send the header with any address.
- The header lists every hop (`client, proxy1, proxy2`), and a client can put
  addresses of its own in front, so RPGAPI reads it from the right, skipping
  the trusted proxies: the first address that is not one of them is the
  client.
- `'*'` trusts every connection and takes the leftmost address; use it only
  when nothing can reach the app except through the proxy.
- Addresses are compared exactly (no ranges such as `10.0.0.0/8`).

The INFO log line for each request shows `remote_ip`, as in
`GET /hello from 203.0.113.9 -> 200, 11 bytes, 3 ms`.

## Request bodies and uploads
`request.body` holds a body of up to 32,000 characters. Bodies can be larger:
up to 1MB by default ([RPGAPI_setMaxRequestSize](Application#rpgapi_setmaxrequestsize),
up to 16,000,000 bytes), sent with a `Content-Length` or with
`Transfer-Encoding: chunked`, and read with
[RPGAPI_readBody](Request#rpgapi_readbody) or
[RPGAPI_readBodyBytes](Request#rpgapi_readbodybytes).

Bodies over that limit can be allowed too, up to a second, larger limit (at
most 2GB), with [RPGAPI_setMaxUploadSize](Application#rpgapi_setmaxuploadsize). Such a
body is not read into memory before your procedure is called: it is read from
the connection as your procedure asks for it, with the same procedures, or
saved with [RPGAPI_saveBody](Request#rpgapi_savebody), so memory stays the same
whatever its size.
- A client that sent `Expect: 100-continue` is only asked for the body when
  your procedure first reads it. A procedure that refuses without reading it
  (say with 403) is never sent it.
- `RPGAPI_bodyLength` is -1 while a chunked body's size is not known yet.
- When the body turns out larger than the upload limit, is not valid, or
  stops arriving for the read timeout, the read ends your procedure with an
  escape message and the request is answered with 413, 400 or 408. Monitor
  for it if your procedure has to clean up.
- A body your procedure does not read is dropped.

Forms with files (`multipart/form-data`) are read part by part with
[RPGAPI_nextPart](Request#rpgapi_nextpart), the same way.

Requests that are refused before your procedures are called:

| Status | When |
| --- | --- |
| 413 Content Too Large | the body is larger than the limit. With `Expect: 100-continue` this is answered before the client sends it |
| 431 Request Header Fields Too Large | the request line and headers are over 32,000 bytes |
| 400 Bad Request | `Content-Length` is not a number, or a chunk is not valid |
| 501 Not Implemented | a `Transfer-Encoding` other than `chunked` |

A procedure that fails with an error it does not handle gets `500 Internal
Server Error`. Your [error handler](Application#rpgapi_seterrorhandler) can answer all of
these itself.

## Authentication
[RPGAPI_getBearerToken](Request#rpgapi_getbearertoken) and
[RPGAPI_getBasicAuth](Request#rpgapi_getbasicauth) read the credentials a client
sends in the `Authorization` header, and
[RPGAPI_checkUserProfile](Request#rpgapi_checkuserprofile) checks a user and password
against IBM i user profiles. Checking them is up to your app, usually in
middleware, so a route never runs without them. Answer `401`; for Basic, add
a `WWW-Authenticate` header, so a browser asks for a user and password:

```rpgle
dcl-proc needLogin;
   dcl-pi *n ind;
      request likeds(RPGAPI_Request) const;
      response likeds(RPGAPI_Response);
   end-pi;
   dcl-s user varchar(256);
   dcl-s password varchar(256);

   if RPGAPI_getBasicAuth(request : user : password) and
      validLogin(user : password);             // your check
      return *on;
   endif;
   response.status = HTTP_UNAUTHORIZED;
   RPGAPI_setHeader(response : 'WWW-Authenticate' : 'Basic realm="orders"');
   return *off;
end-proc;
```

Basic credentials are only encoded, not encrypted, and a bearer token lets
anyone who has it in: serve them over [HTTPS](#https). RPGAPI does not write
the `Authorization` header to the log.

## Streaming responses
`response.body` holds up to 32,000 characters. For anything larger, or to send
rows as they are read, stream the response instead of returning it:
[RPGAPI_beginResponse](Response#rpgapi_beginresponse) with the status and headers,
[RPGAPI_write](Response#rpgapi_write) or [RPGAPI_writeBytes](Response#rpgapi_writebytes) as
often as you like, then [RPGAPI_endResponse](Response#rpgapi_endresponse).
- Writes are collected and sent in pieces of 32KB, so writing a row at a time
  is fine.
- The body is sent with `Transfer-Encoding: chunked`, or with a
  `Content-Length` when you pass its size to `RPGAPI_beginResponse`.
- A response you do not end is ended when your procedure returns. If your
  procedure fails after beginning it, the connection is closed, and the
  client can tell the response is incomplete.
- [Views](Views) are streamed the same way.

## Files and directories
[RPGAPI_sendFile](Response#rpgapi_sendfile) sends an IFS file of any size as it is
stored, and [RPGAPI_serveStatic](Application#rpgapi_servestatic) serves a whole
directory through it.
- The `Content-Type` comes from the extension: `html`, `css`, `js`, `json`,
  `txt`, `csv`, `xml`, `svg`, `png`, `jpg`, `gif`, `ico`, `pdf`, `zip`,
  otherwise `application/octet-stream`. Headers you set on the response are
  sent too, and a `Content-Type` you set is used instead.
- Files are sent as stored, so keep text files in UTF-8 or ASCII, and the job
  needs authority to read them.
- Like Express, it also sends `Last-Modified`, an `ETag`, `Accept-Ranges:
  bytes` and `Cache-Control: public, max-age=0` (unless you set a
  `Cache-Control`), and for a GET it answers `If-None-Match` /
  `If-Modified-Since` with **304 Not Modified** and no body when the client's
  copy is current, and `Range: bytes=...` (one range) with **206 Partial
  Content** and just those bytes, or **416 Range Not Satisfiable** when the
  range is outside the file. Several ranges get the whole file, and so does a
  range whose `If-Range` names an older version of the file.

A directory served with `RPGAPI_serveStatic(app : '/web' : '/www/myapp')`:
- `GET /web/css/app.css` sends `/www/myapp/css/app.css`. `/web/` sends
  `/www/myapp/index.html`, and a directory asked for without its `/` at the
  end (`/web`, `/web/docs`) is redirected to it, so the relative links in its
  `index.html` work. A directory without an `index.html` is not listed.
- Only `GET` and `HEAD` are served, after the middleware (so a login check
  covers the files too) and before the routes. A path with no file behind it
  goes on to the routes, and then to the 404.
- The path is decoded one segment at a time (`%20`, UTF-8 names), and a path
  that could leave the directory is not served: a `.` or `..` segment, or one
  that decodes to one with `/`, `\` or a NUL (`%2e%2e`, `..%2f`). Files and
  directories whose name starts with `.` (such as `.env`) are not served
  either.
- A symbolic link in the directory is followed, wherever it points.

## Working with JSON
RPGAPI hands your procedure the request body as text and sends back the text
you put in `response.body`: building and reading JSON is up to your program.
Do not build JSON by joining strings with your data in them: a quote, a
backslash or a line break in a value breaks the document (or lets a client
change it). Let one of these do it; each escapes values properly and handles
characters outside ASCII. Set `Content-Type: application/json` on the
response either way.

**SQL's JSON functions** are part of Db2 for i, so there is nothing to
install, and they are the shortest way when the data comes from tables:

```
   // one row as an object
exec sql select json_object('id' value id,
                            'first_name' value trim(fname),
                            'last_name' value trim(lname))
           into :json
           from members where id = :id;

   // all rows as an array ('[]' when there are none)
exec sql select coalesce(json_arrayagg(
                  json_object('id' value id, 'title' value title)
                  order by id), '[]')
           into :json
           from notes;

   // fields of the request body; a missing one is null
body = request.body;
exec sql select title, text into :title :title_ind, :text :text_ind
           from json_table(:body, 'lax $'
                columns(title varchar(100) path 'lax $.title',
                        text varchar(2000) path 'lax $.text'));

   // one value, and whether the body is JSON at all
exec sql values json_value(:body, 'lax $.customer') into :customer;
exec sql values case when :body is json then 1 else 0 end into :valid;
```

`JSON_OBJECT` and `JSON_ARRAY` nest, and `ABSENT ON NULL` leaves out null
values. See [notes-api.sqlrpgle](https://github.com/danlong005/RPGAPI/blob/main/examples/notes-api.sqlrpgle) (a whole JSON
API over a table) and [memberships.sqlrpgle](https://github.com/danlong005/RPGAPI/blob/main/examples/memberships.sqlrpgle).

**`DATA-INTO` and `DATA-GEN` with YAJL** map JSON onto RPG data structures,
nested ones and arrays included. They need
[YAJL](https://www.scottklement.com/yajl/), which many IBM i shops have
installed; RPGAPI does not need it. The subfield names are the JSON names:

```
dcl-ds order qualified;
   customer varchar(100);
   num_items int(10:0);             // how many items came (countprefix)
   dcl-ds items dim(20);
      sku varchar(20);
      qty int(10:0);
   end-ds;
end-ds;

data-into order %data(request.body :
                      'case=any countprefix=num_ allowmissing=yes allowextra=yes')
                %parser('YAJL/YAJLINTO');

data-gen status %data(json : 'doc=string output=clear')
                %gen('YAJL/YAJLDTAGEN');
```

Put `DATA-INTO` in a `monitor` block and answer 400 when it fails: the client
sent something that is not JSON, or not the shape you expect.

**YAJL's generator** builds a document piece by piece, for output whose shape
depends on the data:

```
yajl_genOpen(*off);                      // *on: indented, for reading
yajl_beginObj();
yajl_addChar('customer' : order.customer);
yajl_beginArray('items');
for index = 1 to order.num_items;
   yajl_beginObj();
   yajl_addChar('sku' : order.items(index).sku);
   yajl_addNum('qty' : %char(order.items(index).qty));
   yajl_endObj();
endfor;
yajl_endArray();
yajl_endObj();
yajl_copyBuf(0 : %addr(buffer) : %size(buffer) : length);  // 0: the job's CCSID
yajl_genClose();
response.body = %subst(buffer : 1 : length);
```

`yajl_addNum` takes the number as text, and `%char` of a decimal below 1 gives
`.50`, which is not valid JSON: add the leading 0. See
[yajl-orders.rpgle](https://github.com/danlong005/RPGAPI/blob/main/examples/yajl-orders.rpgle), which uses all three YAJL
ways; YAJL has to be in the library list to build and run it.

`request.body` holds bodies of up to 32,000 characters. For larger JSON, read
the body with `RPGAPI_readBody`, or save it with `RPGAPI_saveBody` and parse
the file (`DATA-INTO` with `doc=file`, or YAJL's `yajl_stmf_load_tree`). For
large responses,
see [streaming responses](#streaming-responses).

## Health checks
Load balancers and monitoring tools poll a URL to see whether an API is up,
and take a server out of rotation when it does not answer `200`. A health
check is a route of your own, since only your app knows what it needs to
work, such as its database:

```
RPGAPI_get(app : '/health' : %paddr(health));

dcl-proc health;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
   end-pi;
   dcl-ds response likeds(RPGAPI_Response) inz;
   dcl-s one int(10:0);

   exec sql values 1 into :one;
   RPGAPI_setHeader(response : 'Content-Type' : 'application/json');
   if sqlcode = 0;
      response.status = HTTP_OK;
      response.body = '{"status":"up"}';
   else;
      response.status = 503;               // Service Unavailable: "down"
      response.body = '{"status":"down","sqlcode":' + %char(sqlcode) + '}';
   endif;
   return response;
end-proc;
```

Keep it quick, and keep it out of the way of authentication: put middleware
that checks credentials on the paths that need it (such as `/api`) rather
than on `*`, or let it pass `/health`. With several jobs, each request goes
to whichever job takes it, so a check answered is one job answering; the
INFO log shows every request, and WARN a worker job that ended and was
replaced.

## Not found and errors
Without handlers, a request no route matches is answered with a plain `404`,
and a request that fails with a plain `500` (or `400`, `408`, `413`, `431` or
`501` for a request RPGAPI refused). An API usually wants its own answer, such
as a JSON error body. Two procedures set that up, like a catch-all route and
an error-handling middleware in Express:

```rpgle
RPGAPI_setNotFound(app : %paddr(notFound));          // RPGAPI_setNotFound
RPGAPI_setErrorHandler(app : %paddr(failed));        // RPGAPI_setErrorHandler
```

**The not-found handler** is a route procedure (request in, response out). It
runs when no route matches, after the middleware, so middleware that refuses a
request (such as an API key check) still answers first. A status left at 0 is
sent as `404`. An `OPTIONS` request for a path that has routes is still
answered by RPGAPI with the methods it allows.

```
dcl-proc notFound;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
   end-pi;
   dcl-ds response likeds(RPGAPI_Response) inz;

   response.status = HTTP_NOT_FOUND;
   RPGAPI_setHeader(response : 'Content-Type' : 'application/json');
   response.body = '{"error":"no route for ' + %trim(request.route) + '"}';
   return response;
end-proc;
```

**The error handler** gets the request and an `RPGAPI_Error`, and returns the
response to send. It is called when:

- a route, a middleware or the not-found handler ends with an escape message
  (a failed operation, such as a division by zero, `MCH1211`, or a message
  your code sent). `status` is `500`, and `message_id` and `message_text` are
  the escape message;
- a request body fails while your procedure reads it (too large, a timeout,
  bad chunked or multipart data). `status` is `413`, `408` or `400`, and the
  message is RPGAPI's `CPF9898`, such as `The request body ...`;
- a request is refused before any procedure runs (a body over the limits,
  headers too large, a bad request line). `status` is `413`, `431`, `400` or
  `501`, `message_id` is blank and `message_text` is the status's reason
  phrase, such as `Content Too Large`. The request's fields may be blank.

```
dcl-proc failed;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
      error likeds(RPGAPI_Error) const;
   end-pi;
   dcl-ds response likeds(RPGAPI_Response) inz;

   response.status = error.status;
   RPGAPI_setHeader(response : 'Content-Type' : 'application/json');
   response.body = '{"error":"' + %char(error.status) + '","id":"' +
                   %trim(error.message_id) + '"}';
   return response;
end-proc;
```

A status left at 0 is sent as `error.status`. The failure is still logged
(at `RPGAPI_LOG_ERROR`, "answered by the error handler"), so send the message
text to clients only if they should see it. The handler is not called once a
streamed response has begun: the client has its status already, so the
connection is closed as before. If the error handler fails too, both failures
are logged and the client gets the plain status.

## Logging
RPGAPI can log what it does to the job log of the job serving each request,
to find out what happened when someone reports a problem. It is off unless
you set a level:

```
RPGAPI_setLogLevel(app : RPGAPI_LOG_INFO);
RPGAPI_start(app);
```

| Level | Logs |
| --- | --- |
| `RPGAPI_LOG_OFF` | nothing (the default) |
| `RPGAPI_LOG_ERROR` | procedures that fail, with the exception they ended with (such as `MCH1211 Attempt made to divide by zero`); files that cannot be saved; TLS or port setup that fails |
| `RPGAPI_LOG_WARN` | the above, and requests refused and why (413, 431, 400, 501), request bodies that are too large, not valid or stop arriving, clients that time out or stop taking a response, TLS handshakes that fail |
| `RPGAPI_LOG_INFO` | the above, the settings the server started with, and one line per request: method, path, status, bytes sent and milliseconds |
| `RPGAPI_LOG_DEBUG` | the above, and each connection, the request line and headers, which middleware ran and which route matched, how the body was read, the parts of a multipart body, and what `RPGAPI_sendFile` decided |

Each message is an informational message (`CPF9897`) that starts with
`RPGAPI` and its level, and the messages of one request carry its number in
the job, so they can be picked out of a busy job log:

```
RPGAPI INFO: serving port 8080 in 1 job(s), plain HTTP, request limit 1048576 bytes, ...
RPGAPI DEBUG #4: request GET /boom HTTP/1.1
RPGAPI DEBUG #4: route GET /boom matched
RPGAPI ERROR #4: GET /boom failed: MCH1211 Attempt made to divide by zero for fixed point operation.; answered 500
RPGAPI INFO #4: GET /boom -> 500, 76 bytes, 10 ms
```

Read them with `DSPJOBLOG` for the server's job (`WRKACTJOB`, option 5 then
10), or with SQL, which suits a job log with many messages:

```sql
SELECT message_timestamp, message_text
  FROM TABLE(QSYS2.JOBLOG_INFO('123456/MYUSER/MYAPP'))
  WHERE message_text LIKE 'RPGAPI %';
```

- With several jobs, each logs to its own job log; they all have the name of
  the job you started.
- The values of `Authorization`, `Proxy-Authorization` and `Cookie` headers
  are not logged. Other headers and the request line are, at DEBUG.
- DEBUG and INFO add messages to the job log for every request: a job log that
  fills up wraps or spills to a spooled file depending on the job's
  `LOG` and job message queue settings (`QJOBMSGQMX`, `QJOBMSGQFL`). Use
  them while looking into a problem, and WARN or ERROR otherwise.

## Character sets
RPGAPI sends and receives UTF-8, and converts it to and from the CCSID of the
job the server runs in: requests are converted from UTF-8 to the job's CCSID
before your procedures see them, and responses from the job's CCSID to UTF-8,
so `Content-Length` counts UTF-8 bytes. The library is compiled with
`TGTCCSID(*JOB)` so that its own text is in that CCSID too. Compile your
application the same way; for SQL RPG use `CRTSQLRPGI ... CVTCCSID(*JOB)
COMPILEOPT('TGTCCSID(*JOB)')`. The README's Character sets section explains
what goes wrong without it. The job must not be CCSID 65535, which converts
nothing: give the user profile a CCSID or submit the server with one
(`SBMJOB ... CCSID(37)`), as that section shows.
