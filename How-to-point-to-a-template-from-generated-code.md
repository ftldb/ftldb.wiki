It's very useful to tag generated code with the name of its template. Use the `template_name()` function.
```
comment on table ${tab_name} is 'My table. Generated via ${template_name()}';
```

When you raise an exception in generated code you may want to log not the line of the program unit but the line of its template. Use the `template_line()` function.
```
raise_application_error(-20000, 'Some error occured. Template name: ${template_name()}, line: ${template_line()}');
```

> **Caution**: FreeMarker has a built-in variable `.template_name` that used to return the current template name. But since v.2.3.22 its behavior has changed and it returns the parent template name. Don't use it to point to the generator template. 