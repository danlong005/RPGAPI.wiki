## RPGAPI_Request
What the client sent, handed to every route and middleware.

| Field | |
| --- | --- |
| `method` | `GET`, `POST`, ... (`HEAD` for a HEAD request answered by a GET route) |
| `route` | the path, as it was sent (still URL-encoded) |
| `query_string` | the query string, as it was sent; read values with [RPGAPI_getQueryParam](#rpgapi_getqueryparam) |
| `query_params` | the query values, decoded |
| `params` | the route's `{name}` params, decoded; read them with [RPGAPI_getParam](#rpgapi_getparam) |
| `protocol` | `HTTP/1.1` or `HTTP/1.0` |
| `hostname` | the host the client asked for: the `Host` header without its port, as Express's `req.hostname` (`api.example.com` for `Host: api.example.com:8080`, `[::1]` for `Host: [::1]:3000`, blank without a `Host` header) |
| `headers` | the first 50 headers, with values cut at 1,024 characters: read values with [RPGAPI_getHeader](#rpgapi_getheader) |
| `header_text` | the headers as sent, for `RPGAPI_getHeader` |
| `body` | the body, up to 32,000 characters, converted to the job's CCSID; larger bodies are read with [RPGAPI_readBody](#rpgapi_readbody) |
| `remote_ip` | the client's IP address, as Express's `req.ip`; see [client address](Guides#client-address) |
| `connection_ip` | the address the connection came from (a proxy's, behind one) |

<details><summary>The declaration</summary>

```rpgle
dcl-ds RPGAPI_Request qualified template;
   body varchar(32000);
   headers likeds(RPGAPI_header_ds) dim(100);
   hostname char(250);
   method char(10);
   params likeds(RPGAPI_param_ds) dim(100);
   protocol char(8);
   query_params likeds(RPGAPI_param_ds) dim(100);
   query_string char(1024);
   route char(250);
   header_text varchar(32000);
   remote_ip varchar(45);
   connection_ip varchar(45);
end-ds;
```
</details>

## RPGAPI_getParam
```rpgle
value = RPGAPI_getParam(request : name)       // varchar(1024)
```
A route param, from a `{name}` segment of the route's path, as text: convert
it as needed.

```rpgle
RPGAPI_get(app : '/v1/things/{id}' : %paddr(showThing));
...
id = %int(RPGAPI_getParam(request : 'id'));
```
Params are URL-decoded, as Express does: `%20` becomes a space and `%C3%BC` a
`ü` (escapes are read as UTF-8, then converted to the job's CCSID). A `+`
stays a `+`. An escape that is not two hex digits, or bytes that are not
UTF-8, are left as they were sent. Routes are matched on the path as it was
sent, so an encoded `/` (`%2F`) stays inside its segment and arrives in the
param.

## RPGAPI_getQueryParam
```rpgle
value = RPGAPI_getQueryParam(request : name)  // varchar(1024)
```
A value from the query string, such as `q` in `?q=fish`, decoded as params
are, with `+` as a space too. The name is matched in any case. The whole
query string, as sent, is `request.query_string`.

```rpgle
search = RPGAPI_getQueryParam(request : 'q');
```

## RPGAPI_getHeader
```rpgle
value = RPGAPI_getHeader(request : name)      // varchar(32000)
```
A request header. The name is matched in any case, `''` is returned for a
header that was not sent, and the whole value is returned however long it
is, such as a long bearer token or a large `Cookie` header.

```rpgle
type = RPGAPI_getHeader(request : 'Content-Type');
```

## RPGAPI_getCookie
```rpgle
value = RPGAPI_getCookie(request : name)      // varchar(4096)
```
A cookie the browser sent, from the `Cookie` header. The name is matched
exactly (cookie names are case-sensitive), a value in quotes comes back
without them, and `%XX` escapes are decoded, as Express's `req.cookies` does,
so a value set with [RPGAPI_setCookie](Response#rpgapi_setcookie) comes back as it
was set. A cookie that was not sent gives `''`.

```rpgle
session_id = RPGAPI_getCookie(request : 'session');
```

## RPGAPI_getFormParam
```rpgle
value = RPGAPI_getFormParam(request : name : occurrence?)   // varchar(32000)
```
A field of an HTML form body: a form sent with `method="post"` (and no
`enctype`) arrives as `application/x-www-form-urlencoded`, such as
`name=J%C3%BCrgen+Long&tag=a&tag=b`. Fields are decoded as query values are.

```rpgle
name = RPGAPI_getFormParam(request : 'name');          // Jürgen Long
second_tag = RPGAPI_getFormParam(request : 'tag' : 2); // b
```
- The name is matched in any case. `occurrence` picks the nth field of that
  name, for checkboxes and multiple selects; past the last one it is `''`.
- A field that was not sent, or was sent empty, gives `''`, and so does any
  body with another `Content-Type`.
- Values can be up to 32,000 characters, such as a long `<textarea>`, and the
  whole body is searched, also past what `request.body` holds; a body larger
  than the request size limit, which is streamed from the connection, is not.
- Forms with files (`enctype="multipart/form-data"`) are read with
  [RPGAPI_nextPart](#rpgapi_nextpart).

## RPGAPI_getBearerToken
```rpgle
token = RPGAPI_getBearerToken(request)        // varchar(16000)
```
The token of an `Authorization: Bearer <token>` header (API keys, JWTs, OAuth
access tokens), or `''` when the request has none. The scheme is matched in
any case. Checking it is up to your app; see
[authentication](Guides#authentication).

## RPGAPI_getBasicAuth
```rpgle
found = RPGAPI_getBasicAuth(request : user : password)   // ind
```
Decodes the user and password of an `Authorization: Basic ...` header (curl
`-u`, a browser's login prompt) into `user` and `password` (`varchar(256)`
each), and returns `*on`; `*off` when there are none (no header, another
scheme, or a value that is not base64 or has no `:`). The password may contain
colons; both are read as UTF-8. See [authentication](Guides#authentication).

```rpgle
if RPGAPI_getBasicAuth(request : user : password);
   ...
endif;
```

## RPGAPI_checkUserProfile
```rpgle
valid = RPGAPI_checkUserProfile(user : password : messageId?)   // ind
```
Whether the password is right for an IBM i user profile, with the system's
`QSYGETPH` API, so an API can use the sign-on its users already have. The
handle it gets is released at once, so your job keeps running as its own
user.

```rpgle
if RPGAPI_getBasicAuth(request : user : password) and
   RPGAPI_checkUserProfile(user : password : message_id);
   ...                                        // signed on as user
endif;
```
`messageId` (`char(7)`) tells you why not, for your log (not for the client):
`CPF22E2` for a wrong password, which the system also answers for a user that
does not exist, `CPF22E3` for a disabled profile, `CPF22E4` for an expired
password. Before asking the system, it refuses a user name starting with `*`
(such as `*CURRENT`) or longer than 10 characters, an empty password, and
`*NOPWD`, `*NOPWDCHK` and `*NOPWDSTS`, which would otherwise get a handle
without any password.

Know what it means before you use it:
- Every wrong password counts toward the system's limit on sign-on attempts
  (system value `QMAXSIGN`), exactly as at a sign-on screen. A client that
  guesses can disable a real user's profile, which then cannot sign on
  anywhere until it is re-enabled. Allow it only over HTTPS, only for the
  users who need it, and consider limiting attempts per client address
  (`request.remote_ip`).
- A client that has the password can use the API as that user: use it for
  users you would trust with it, and check what each may do in your app.
- Checking a password takes the system some time; for many requests from the
  same client, sign on once and give the client a token of your own.

## RPGAPI_bodyLength
```rpgle
size = RPGAPI_bodyLength(request)             // int(10:0)
```
The body's size in bytes, as sent; -1 while the size of a chunked body being
streamed is not known yet.

## RPGAPI_readBody
```rpgle
piece = RPGAPI_readBody(request)              // varchar(32000)
```
The next piece of the body as text in the job's CCSID, `''` at its end. Any
body, whatever its size, can be read this way; `request.body` only holds the
first 32,000 characters.

```rpgle
piece = RPGAPI_readBody(request);
dow piece <> '';
   ...
   piece = RPGAPI_readBody(request);
enddo;
```
It reads from the same position as [RPGAPI_readBodyBytes](#rpgapi_readbodybytes),
so use one or the other for a request. See
[request bodies and uploads](Guides#request-bodies-and-uploads) for bodies that are
streamed from the connection.

## RPGAPI_readBodyBytes
```rpgle
count = RPGAPI_readBodyBytes(request : %addr(buffer) : %size(buffer))   // int(10:0)
```
Copies up to `size` bytes of the body, as they were sent, without conversion,
into `buffer`, for binary content such as images and PDFs. Returns how many,
0 at the end.

```rpgle
count = RPGAPI_readBodyBytes(request : %addr(buffer) : %size(buffer));
dow count > 0;
   ...
   count = RPGAPI_readBodyBytes(request : %addr(buffer) : %size(buffer));
enddo;
```

## RPGAPI_saveBody
```rpgle
saved = RPGAPI_saveBody(request : path)       // ind
```
Writes the body, unconverted, to an IFS file (`varchar(1024)`), replacing it.
`*off` when the file cannot be created. With
[RPGAPI_setMaxUploadSize](Application#rpgapi_setmaxuploadsize), the body goes from the
connection to the file without being held in memory.

```rpgle
if RPGAPI_saveBody(request : '/uploads/' + name);
   response.status = HTTP_CREATED;
endif;
```

## RPGAPI_Part
A part of a `multipart/form-data` body, filled in by
[RPGAPI_nextPart](#rpgapi_nextpart).

| Field | |
| --- | --- |
| `name` (`varchar(256)`) | the form field's name |
| `filename` (`varchar(1024)`) | the file's name as the client sent it, `''` for a field that is not a file. Never use it as a path |
| `content_type` (`varchar(256)`) | the part's `Content-Type`, such as `image/png` |

## RPGAPI_nextPart
```rpgle
more = RPGAPI_nextPart(request : part)        // ind
```
Moves to the next part of a `multipart/form-data` body (a form with a file
input, `curl -F`) and describes it in `part`, an
[RPGAPI_Part](#rpgapi_part). Returns `*off` at the end, and for a body that is
not `multipart/form-data`.

```rpgle
dcl-ds part likeds(RPGAPI_Part);

dow RPGAPI_nextPart(request : part);
   if part.filename = '';
         // a form field: its text, in pieces for long values
      value = RPGAPI_readPart(request);
   else;
         // a file: save it, or read it with RPGAPI_readPartBytes
      size = RPGAPI_savePart(request : '/uploads/' + %char(%timestamp()));
   endif;
enddo;
```
- Parts are read from the body as you go, never all at once, so the size of
  the files is only bounded by the request and upload limits. Allow larger
  uploads with [RPGAPI_setMaxUploadSize](Application#rpgapi_setmaxuploadsize).
- Whatever you do not read of a part is skipped when you move to the next.
- A body that is not valid multipart ends your procedure with an escape
  message and a 400, like the other body errors.
- Use either the parts or `RPGAPI_readBody` / `RPGAPI_readBodyBytes` for a
  request, not both.

## RPGAPI_readPart
```rpgle
piece = RPGAPI_readPart(request)              // varchar(32000)
```
The next piece of the current part as text in the job's CCSID, `''` at its
end.

## RPGAPI_readPartBytes
```rpgle
count = RPGAPI_readPartBytes(request : %addr(buffer) : %size(buffer))   // int(10:0)
```
Copies up to `size` bytes of the current part, unconverted, to `buffer`.
Returns how many, 0 at its end.

## RPGAPI_savePart
```rpgle
size = RPGAPI_savePart(request : path)        // int(10:0)
```
Writes the rest of the current part, unconverted, to an IFS file, replacing
it. Returns the bytes written, -1 when the file cannot be created. Build the
path yourself: never from `part.filename`.
