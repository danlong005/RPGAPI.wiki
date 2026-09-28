RPGAPI is a web framework for ILE RPG in the spirit of Express. This page
describes every procedure, data structure and constant that `rpgapi_h.rpgle`
declares, grouped the way Express groups its API: the application, the
request, the response, and views. The guides at the end explain how the
pieces work together (several jobs, HTTPS, CORS, uploads, JSON, logging, and
so on).

New to RPGAPI? Start with the [Quick Start](https://github.com/danlong005/RPGAPI/blob/main/QuickStart.md), and see
[examples](https://github.com/danlong005/RPGAPI/blob/main/examples/README.md) for complete apps.

In the signatures, a parameter ending in `?` can be left out.

The same reference is a web page with a sidebar in
[docs/index.html](https://github.com/danlong005/RPGAPI/blob/main/docs/index.html), for GitHub Pages or to open locally;
`python3 docs/build.py` builds it from this file.

## Getting started

### A route procedure
A route is a procedure that takes the request and returns the response:

```rpgle
dcl-proc index;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
   end-pi;
   dcl-ds response likeds(RPGAPI_Response) inz;

   // ...your code...

   response.status = HTTP_OK;
   response.body = 'Hello';
   return response;
end-proc;
```

Declare the response with `inz`, in the procedure. Without it, RPG fills the
data structure with blanks, which leaves `status` a meaningless number, and a
response declared outside the procedure keeps the headers of earlier
requests.

### A middleware procedure
Middleware runs before the route and can end the request itself. It gets the
request and the response, and returns `*on` to go on to the route, or `*off`
to answer with the response it set:

```rpgle
dcl-proc checkAuth;
   dcl-pi *n ind;
      request likeds(RPGAPI_Request) const;
      response likeds(RPGAPI_Response);
   end-pi;

   if RPGAPI_getBearerToken(request) = '';
      response.status = HTTP_UNAUTHORIZED;
      return *off;
   endif;
   return *on;
end-proc;
```

### Starting the app
Declare the app, `clear` it, register routes and settings, and start it:

```rpgle
dcl-ds app likeds(RPGAPI_App);

clear app;
RPGAPI_get(app : '/' : %paddr(index));
RPGAPI_start(app : 3000);

*inlr = *on;
return;
```

`RPGAPI_start` serves requests until its job ends, so run the program in a job
of its own (`SBMJOB CMD(CALL PGM(MYLIB/MYAPP))`) and end that job to stop the
server. Compile with `TGTCCSID(*JOB)` (see [character sets](Guides#character-sets)).
