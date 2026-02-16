Changes the default value of an option for current and future sessions.

## Parameters

* `option`: `str`

    The name of the option.

* `value`: `Any`

    The new default value. Must use the correct type for the given option. Use `None` to
    remove a preference.

## Returns

`None`

## Examples

Setting and removing a preference:

```
>>> br.options.set_preference("add_no_hitters", True)
>>> br.options.add_no_hitters
True
>>> br.options.set_preference("add_no_hitters", None)
>>> br.options.add_no_hitters
False
```

Session-level changes to option values persist:

```
>>> br.options.max_retries = 3
>>> br.options.set_preference("max_retries", 5)
>>> br.options.max_retries
3
>>> br.options.max_retries = None
>>> br.options.max_retries
5
```
