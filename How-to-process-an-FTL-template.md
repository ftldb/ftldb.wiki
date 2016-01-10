An FTL template may be processed either to a CLOB or to a special `script_ot` object. The template may be passed to the processing method by name or by content.

If you want simply to process and print the result as is, use the following code:
```
create or replace package my_templ as
$if false $then
<#assign x = 1 + 2/>
${x}
$end
end;
/

declare
  c clob;
begin
  c := ftldb.ftldb_api.process_to_clob('my_templ');
  ftldb.clob_util.show(c);
end;
/
```


An example of processing a template and returning the result as a `script_ot` object, which may be printed or executed:
```
create or replace package my_templ as
$if false $then
<#assign x = 1 + 2/>
create table t${x} (
  a number,
  b number
)
${"/"}

comment on table t${x} is 'My table'
${"/"}
$end
end;
/

begin
  ftldb.ftldb_api.process('my_templ').exec(true);
end;
/
```

Note that statements are separated by `${"/"}`.

Explore the `ftldb_api` package to learn all the possible options.