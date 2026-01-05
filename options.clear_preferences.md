Resets option preferences for current and future sessions.

## Parameters

None.

## Returns

`None`

## Examples

Changes take effect immediately:

```
>>> br.options.set_preference("print_pages", True)
>>> br.options.print_pages
True
>>> br.options.clear_preferences()
>>> br.options.print_pages
False
```

Session-level changes to option values persist:

```
>>> br.options.set_preference("max_retries", 5)
>>> br.options.max_retries
5
>>> br.options.max_retries = 3
>>> br.options.clear_preferences()
>>> br.options.max_retries
3
```
