## RPGAPI_Response
What a route returns: the status, the headers and the body. Declare it with
`inz` in the procedure (see [a route procedure](Home#a-route-procedure)). After
the response, the connection is kept open for the client's next request (see
[keep-alive and timeouts](Guides#keep-alive-and-timeouts)).

| Field | |
| --- | --- |
| `status` | the status code, such as `HTTP_OK` (see [status codes](Constants-and-other-data-structures#status-codes)) |
| `headers` | up to 100 headers; set them with [RPGAPI_setHeader](#rpgapi_setheader) |
| `body` | the body, up to 32,000 characters, sent as UTF-8. For more, stream the response (see [RPGAPI_beginResponse](#rpgapi_beginresponse)) |

```rpgle
response.status = HTTP_CREATED;
response.body = '{"id":5}';
RPGAPI_setHeader(response : 'Content-Type' : 'application/json');
return response;
```
The body is sent exactly as it is set, blanks included. When you set it from
a fixed-length (`char`) field, trim it, or its trailing blanks go out too:
`response.body = %trim(row.name);`.

<details><summary>The declaration</summary>

```rpgle
dcl-ds RPGAPI_Response qualified template;
   body varchar(32000);
   headers likeds(RPGAPI_header_ds) dim(100);
   status int(10:0);
end-ds;
```
</details>

## RPGAPI_setHeader
```rpgle
RPGAPI_setHeader(response : name : value)
```
Adds a response header: `name` (`char(50)`), `value` (`varchar(1024)`).

```rpgle
RPGAPI_setHeader(response : 'Content-Type' : 'application/json');

response.status = HTTP_FOUND;                          // a redirect
RPGAPI_setHeader(response : 'Location' : '/api/v1/memberships/5');
```
Up to 100 headers can be set. `Connection`, `Content-Length` and
`Transfer-Encoding` are set by RPGAPI from how the body is sent; values you
set for them are left out. A line break in a header name or value becomes a
blank, so request data you put in a header (a file name, a redirect) cannot
add headers of its own.

## RPGAPI_setResponse
```rpgle
return RPGAPI_setResponse(request : status)   // RPGAPI_Response
```
A response that is just a status, with no body or headers, as Express's
`res.sendStatus`.

```rpgle
return RPGAPI_setResponse(request : HTTP_NO_CONTENT);
```

## RPGAPI_setCookie
```rpgle
RPGAPI_setCookie(response : name : value : options?)
```
Adds a `Set-Cookie` header; call it once per cookie. Without
[options](#rpgapi_cookieoptions) the cookie is for the whole site (`Path=/`)
and lasts until the browser closes.

```rpgle
RPGAPI_setCookie(response : 'theme' : 'dark');

dcl-ds options likeds(RPGAPI_CookieOptions) inz(*likeds);
options.max_age = 3600;          // seconds; Expires is sent too
options.http_only = *on;         // not readable from JavaScript
options.secure = *on;            // HTTPS only
options.same_site = 'Lax';       // Strict, Lax or None
RPGAPI_setCookie(response : 'session' : session_id : options);
```
This sends `Set-Cookie: session=...; Max-Age=3600; Path=/; Expires=...;
HttpOnly; Secure; SameSite=Lax`. The value is sent `%XX` encoded as UTF-8, as
Express does, so it can hold spaces, `;` and characters outside ASCII;
[RPGAPI_getCookie](Request#rpgapi_getcookie) decodes it. Browsers need `secure` for
`SameSite=None`.

A name that is not one a cookie can have (it has to be letters, digits or
``!#$%&'*+-.^_`|~``), a `path` or `domain` with a `;`, an unknown
`same_site`, or a cookie longer than the 1,024 characters a response header
holds ends your procedure with an escape message (`CPF9898`) that says which;
the request is answered with a 500, and the message is logged at
`RPGAPI_LOG_ERROR`.

## RPGAPI_CookieOptions
The attributes of a cookie, for [RPGAPI_setCookie](#rpgapi_setcookie) and
[RPGAPI_clearCookie](#rpgapi_clearcookie). Declare it with `inz(*likeds)` and
set what you need.

| Field | Attribute | Default |
| --- | --- | --- |
| `path` (`varchar(256)`) | `Path` | `/` |
| `domain` (`varchar(256)`) | `Domain` | none: only the host that set it |
| `max_age` (`int(10:0)`) | `Max-Age` and `Expires` | 0: until the browser closes |
| `http_only` (`ind`) | `HttpOnly` | off |
| `secure` (`ind`) | `Secure` | off |
| `same_site` (`varchar(6)`) | `SameSite` (`Strict`, `Lax` or `None`) | none: the browser decides |

## RPGAPI_clearCookie
```rpgle
RPGAPI_clearCookie(response : name : options?)
```
Tells the browser to delete a cookie (`Max-Age=0` and an `Expires` in 1970).
Pass the same `path` and `domain` it was set with.

```rpgle
RPGAPI_clearCookie(response : 'session');
```

## RPGAPI_beginResponse
```rpgle
RPGAPI_beginResponse(response : length?)
```
Starts a streamed response: sends the status and headers of `response` (a
status of 0 is 200). Write the body with [RPGAPI_write](#rpgapi_write) and
[RPGAPI_writeBytes](#rpgapi_writebytes) in as many pieces as you like, then
[RPGAPI_endResponse](#rpgapi_endresponse). For bodies over 32,000 characters,
or rows sent as they are read.

```rpgle
RPGAPI_setHeader(response : 'Content-Type' : 'application/json');
RPGAPI_beginResponse(response);
RPGAPI_write('[');
// ... RPGAPI_write(...) for each row ...
RPGAPI_write(']');
RPGAPI_endResponse();
return response;            // not sent again: the response has gone out
```
The body is sent with `Transfer-Encoding: chunked`, or up to the connection's
close for an HTTP/1.0 client. When you know its size in bytes up front, pass
`length` and it is sent with a `Content-Length` instead. See
[streaming responses](Guides#streaming-responses).

## RPGAPI_write
```rpgle
RPGAPI_write(text)
```
Adds text (`varchar(32000)`) to a streamed response, converted from the job's
CCSID to UTF-8. Writes are collected and sent in pieces of 32KB, so writing a
row at a time is fine. After the client has stopped taking the response (the
write timeout), it does nothing, so a procedure writing rows still runs to
its end.

## RPGAPI_writeBytes
```rpgle
RPGAPI_writeBytes(%addr(buffer) : length)
```
Adds `length` bytes at `buffer` to a streamed response, as they are, for
binary content.

## RPGAPI_writeHtml
```rpgle
RPGAPI_writeHtml(text)
```
Adds text to a streamed response as HTML shows it: `&`, `<`, `>`, `"` and `'`
become entities, so a value from a user or a table cannot add tags or scripts
to a page. It is what `<%= %>` does in a [view](Views).

## RPGAPI_escapeHtml
```rpgle
html = RPGAPI_escapeHtml(text)                // varchar(192000)
```
Text with `&`, `<`, `>`, `"` and `'` as HTML entities (`&amp;` `&lt;` `&gt;`
`&quot;` `&#39;`), for building HTML yourself.

## RPGAPI_endResponse
```rpgle
RPGAPI_endResponse()
```
Finishes a streamed response. A response you do not end is ended when your
procedure returns.

## RPGAPI_sendFile
```rpgle
sent = RPGAPI_sendFile(response : path)       // ind
```
Sends an IFS file of any size as it is stored, with the status and headers of
`response`, a `Content-Length`, and a `Content-Type` from its extension unless
`response` has one. Returns `*off`, having sent nothing, when the file cannot
be opened or the path contains a `..` segment, so your procedure can answer
instead.

```rpgle
if not RPGAPI_sendFile(response : '/www/files/' + RPGAPI_getParam(request : 'name'));
   response.status = HTTP_NOT_FOUND;
endif;
return response;
```
It answers conditional and range requests as Express does; see
[files and directories](Guides#files-and-directories).

## RPGAPI_render
```rpgle
return RPGAPI_render(template : %addr(data)? : response?)   // RPGAPI_Response
```
Sends a [view](Views): a template of HTML with RPG in it (`varchar(1024)`),
given the route's data structure by its address. The page streams as
`text/html; charset=utf-8`, or with the status and headers of `response`,
such as a 400 or a cookie. A template that cannot be compiled is answered
with a 500 naming why.

```rpgle
dcl-ds model likeds(customers_t) inz;
// ...fill model...
return RPGAPI_render('customers.erpg' : %addr(model));

return RPGAPI_render('about.erpg');                        // no data
return RPGAPI_render('form.erpg' : %addr(model) : response); // response.status = 400
```
