## How views work
A view is a page written as HTML with RPG inside tags, the way Express apps
use EJS templates. The route fills a data structure the usual way (a fetch, a
`CHAIN`, a loop) and passes its address to [RPGAPI_render](Response#rpgapi_render);
the view bases the same data structure on that address and writes the page,
which is streamed to the browser. It is like calling a program with a
parameter.

Put the data structure in a copybook next to the views, so the route and the
view are sure to agree on it (`views/customers_t.rpgleinc`):
```rpgle
**free
dcl-ds customer_t qualified template;
   name varchar(50);
   city varchar(50);
   balance packed(11:2);
end-ds;
dcl-ds customers_t qualified template;
   title varchar(100);
   count int(10:0);
   customers likeds(customer_t) dim(500);
end-ds;
```
The route:
```rpgle
/include 'customers_t.rpgleinc'

dcl-proc listCustomers;
   dcl-pi *n likeds(RPGAPI_Response);
      request likeds(RPGAPI_Request) const;
   end-pi;
   dcl-ds model likeds(customers_t) inz;

   model.title = 'Customers';
   // ...fill model.customers and model.count...
   return RPGAPI_render('customers.erpg' : %addr(model));
end-proc;
```
The view, `views/customers.erpg`:
```
<%! /include 'customers_t.rpgleinc'
     dcl-ds model likeds(customers_t) based(RPGAPI_data);
     dcl-s i int(10:0); -%>
<h1><%= model.title %></h1>
<ul>
<% for i = 1 to model.count; -%>
  <li><%= model.customers(i).name %>, <%= model.customers(i).city %>: <%= model.customers(i).balance %></li>
<% endfor; -%>
</ul>
```
Call the data structure `model`, or anything but `page`, which is a reserved
word in RPG.

RPG cannot run code it reads while it runs, so RPGAPI compiles each view into
a program the first time it is asked for, and again whenever the template or
a copybook it includes changes: edit a view and refresh the page. That first
request takes a few seconds; the rest just call the program. With
[compression](Guides#compression) on, views are gzipped like any text.

Two complete apps show views at work:
- [examples/html-page.sqlrpgle](https://github.com/danlong005/RPGAPI/blob/main/examples/html-page.sqlrpgle): a library's
  tables, fetched from the SQL catalog into the route's data structure, in
  the app's layout.
- [examples/guestbook.rpgle](https://github.com/danlong005/RPGAPI/blob/main/examples/guestbook.rpgle): no SQL. The notes are
  an RPG array; the view has `if`/`else`, a form it posts back to, what
  visitors typed escaped, and a 400 with the page when a field is missing
  (`RPGAPI_render`'s `response`).

## Tags
| Tag | |
| --- | --- |
| `<% code %>` | RPG statements: `for`, `if`, `dow`, `exec sql`, calls. Each ends with `;` as usual |
| `<%= expr %>` | A value, HTML-escaped: `&`, `<`, `>`, `"` and `'` become entities, so a value from a user or a table cannot add tags or scripts to the page. Numbers and dates are formatted with `%char` |
| `<%- expr %>` | A value as it is, for HTML you built and trust |
| `<%# text %>` | A comment, left out of the page |
| `<%! decls %>` | Declarations: `/include` of a copybook, `dcl-ds ... based(RPGAPI_data)`, `dcl-s`, `dcl-c`. They go first in the view's program wherever they are in the template |
| `<%@ layout('name') %>` | The [layout](#layouts) this view is written into, instead of the app's; `layout('')` for none |
| `<%%` | A literal `<%` |
| `-%>` | Ends any tag and leaves out the line break after it, so a line holding only a tag leaves no blank line in the page |

Everything else is text, written as it is. A view can run its own SQL too,
`exec sql` and all; it is then compiled with `CRTSQLRPGI`. Close the cursors
it opens.

## RPGAPI_data
In a view, the pointer the route passed to `RPGAPI_render` (or `*null`). Base
the view's data structure on it:
```rpgle
dcl-ds model likeds(customers_t) based(RPGAPI_data);
```
The view reads the route's data in place, with its own types: nothing is
copied or converted, and the data stays where it is while the page is
written, since the view runs inside the `RPGAPI_render` call.

A pointer carries no type: if the route and the view declared the data
differently, the view would read the wrong bytes, as with a program called
with the wrong parameters. The shared copybook is what prevents it, and a
view is compiled again when its copybook changes. Recompile the route's
program too when a copybook changes.

## RPGAPI_include
```rpgle
RPGAPI_include(template : %addr(data)?)
```
In a view, writes another view in place: with this view's data, or other data,
such as part of this view's (the title, one row). Shared headers and footers
are views of their own.

```
<% RPGAPI_include('nav.erpg' : %addr(model.head)); -%>
<% for i = 1 to model.count; -%>
<%    RPGAPI_include('row.erpg' : %addr(model.customers(i))); -%>
<% endfor; -%>
```

## Layouts
A layout is the page around your views: the head, navigation and footer
every page shares, written once. It is a template like any view, with
`<% RPGAPI_body(); %>` where the view goes, and
[RPGAPI_setLayout](Application#rpgapi_setlayout) makes it the app's:

```
<%! /include 'layout_t.rpgleinc'
     dcl-ds head likeds(layout_t) based(RPGAPI_data); -%>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title><%= head.title %></title>
</head>
<body>
<h1><%= head.title %></h1>
<% RPGAPI_body(); -%>
</body>
</html>
```
- The layout gets the same data as the view, so it reads the start of the
  view's data structure. Put what it shows in a data structure of its own
  (`layout_t` above: the title) and start every page's data structure with
  it, `head likeds(layout_t)`; the route sets `model.head.title`.
- The layout's top is written, then the view, then the rest: the page still
  streams. A view that does not compile, or a layout that does not, gets the
  error page, before anything is sent.
- A view picks another layout, or none, with a tag in it, anywhere:
  `<%@ layout('admin.erpg') %>`, `<%@ layout('') %>`. It is read when the
  template is, since the layout runs first.
- Only views rendered with `RPGAPI_render` get a layout: views included with
  `RPGAPI_include` go into their page as they are, and a layout is not put in
  another layout.

Both examples use one: [views/layout.erpg](https://github.com/danlong005/RPGAPI/blob/main/examples/views/layout.erpg).

## RPGAPI_body
```rpgle
RPGAPI_body()
```
In a [layout](#layouts), writes the view it is written around, once. In a
view that is not in a layout, it does nothing.

## Where views are compiled
[RPGAPI_setViews](Application#rpgapi_setviews) names the directory and the library. A
template path that does not start with `/` is relative to that directory (the
job's current directory without it), and so are the copybooks a view
includes. The programs go into the library named, or the library of the app's
program, and are named `RV` and 8 hex digits, after the template's file name
and content and its copybooks' content. The job needs the ILE RPG compiler
(5770WDS) and authority to create programs there. When a view is compiled
again, its older versions in the library are deleted (a program's text names
its template); one another job is running at that moment stays until the next
time. Any `RV...` program can be deleted: it is compiled again when it is
needed.

## ERPG
```
CALL PGM(MYLIB/ERPG) PARM('/home/me/myapp/views/customers.erpg' 'MYVIEWS')
```
`ERPG`, which `make all` builds, compiles one view into a library ahead of
time. For a server without the compiler, compile the views where there is
one, and bring the library along: a view is found by its name and content, so
the same template uses the same program. It is also a quick way to check a
template: one that does not compile ends `ERPG` with `CPF9898` and the errors.

## When a view is wrong
A view that does not compile, or a template with a tag that is never closed,
is answered with a 500 page listing the errors at their template lines, such
as `customers.erpg:7: RNF7030 The name or indicator NMAE is not defined.`,
and logged at ERROR. Every line of the generated program carries a comment
naming its template line (the source is in `/tmp/RPGAPI_RV....rpgle`). A
view that fails while it runs ends the page there, as a streamed response
does.

Good to know:
- Templates are UTF-8, with or without a byte order mark; Windows line breaks
  are fine. Their text goes through the job's CCSID, as everything written
  with [RPGAPI_write](Response#rpgapi_write) does.
- Not in this version: EJS's `<%_ _%>`, and passing a view the request
  itself (pass what it needs in the data).
