An FTL template may be processed either to a CLOB or to a special `script_ot` object. The template may be passed to the processing method by name or by content.

An example of processing a template and returning the result as a `script_ot` object, which may be printed or executed:
```
declare
  scr ftldb.script_ot;
begin
  scr := ftldb.ftldb_api.process('test%templ1');
  scr.show();
end;
/
```

Explore the `ftldb_api` package to learn all the possible options.