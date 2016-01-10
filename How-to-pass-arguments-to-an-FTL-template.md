Arguments are passed to a template as a collection of strings and are accessible via `template_args` sequence.

It is recommended to declare template arguments needed for its processing in the beginning of its body as an explicit contract. Look at the following example:
```
<#assign tab_name = template_args[0]/> <#-- string -->
<#assign is_partitioned = template_args[1]?eval/> <#-- boolean -->
<#assign partitioning_meta = template_args[2]!'{}'?eval> <#-- map(part_column, num_of_part) optional -->

create table ${tab_name} (
  id number,
  val varchar2(10),
  pkey number
)
<#if is_partitioned>
partition by hash(${partitioning_meta.part_column}) partitions ${partitioning_meta.num_of_part?c}
</#if>
```

We declared three arguments and wrote their descriptions. Now everyone knows that this tempalte may be processed only with 2 or 3 arguments passed.

#### Server-side
```
begin
  ftldb.ftldb_api.process(
    'tab_templ',
    ftldb.varchar2_nt('my_tab', 'true', '{"part_column" : "pkey", "num_of_part" : 32}')
  ).show();
  ftldb.ftldb_api.process(
    'tab_templ',
    ftldb.varchar2_nt('my_tab', 'false')
  ).show();
end;
/
```

#### Client-side
```
java -cp * ftldb.CommandLine @tab_templ.ftl "my_tab" "true" "{'part_column' : 'pkey', 'num_of_part' : 32}"
java -cp * ftldb.CommandLine @tab_templ.ftl "my_tab" "false"
```

---


In order to include a parameterized template use the `include` macro from the `standard.ftl`:
```
<#import "@ftldb/std.ftl" as std>
<@std.include "@mytempl.ftl", ['arg1', 'arg2', 'arg3'] />
```