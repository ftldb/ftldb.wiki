FTL templates are stored inside PL/SQL program unit bodies.

In order to place a template into a program unit you have to create a non-compiled section in the latter with the aid of PL/SQL conditional compilation directives:
```
$if false $then
This section of code is non-compiled due to false condition. You can place any non-PL/SQL code here.
$end
```

A template may be either *anonymous* or *named*.

#### Anonymous templates
An anonymous template must be the only template in its host object. The template resides in a non-compiled section and occupies it entirely.
An example of an anonymous template placed in the `test` package specification:
```
create or replace package test as
$if false $then
<#assign x = 1 + 1/>
${x}
$end
end;
/
```

You must use only `false` or `null` explicit conditions in order to let the FTLDB parser recognize anonymous templates.

In order to refer to an anonymous template you must specify its host object name (use the standard Oracle name pattern `[schema.]objname[@dblink]`), e.g.:
```
<#import "ftldb.standard_ftl" as std>
```

FTLDB seeks anonymous templates in object bodies greedily, so the following package contains not what you might expect:
```
create or replace package test2 as
$if false $then
<#assign x = 1 + 1/>
${x}
$end

$if false $then
<#assign y = 2 + 3/>
${y}
$end
end;
/
```

FTLDB would find a template starting from `<#assign x = 1 + 1/>` and ending with `${y}`.

#### Named templates
In order to store several templates in a single object correctly you must place them in named sections. A named section is a fragment of code bounded between two special comment tags: `--%begin <NAME>` and `--%end <NAME>`, where `<NAME>` is the section name (the syntax is case- and space-insensitive).

Below are three named templates declared in the `test2` package specification:
```
create or replace package test2 as
$if false $then
--%begin templ1
<#assign x = 1 + 1/>
${x}
--%end templ1
$end

$if false $then
--%begin templ2
<#assign y = 2 + 3/>
${y}
--%end templ2

--%begin templ3
<#assign z = 3 + 5/>
${z}
--%end templ3
$end
end;
/
```

In order to refer to a named template you must specify its host object and section names (use the following pattern: `[schema.]objname%secname[@dblink]`), e.g.:
```
ftldb_api.process('test2%templ1').show();
``` 

In opposite to the previous case the search of a named template is lazy. The content of the 1st occurence of the sought section is returned by default.

#### Non-FTL templates
You can use FTLDB not only for storing and getting FTL templates. The format of named section boundaries allows you to use them anywhere in PL/SQL code and store *precompiled* and *validated* PL/SQL templates.

Explore the `ftldb.source_util` package API and learn how to extract and replace code sections in any Oracle object source.