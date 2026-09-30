Configurable options for changing brlib's behavior, each of which can be read or set as an
attribute. When setting an option's value, the type must match that of the option's default
value, unless the assigned value is `None`, which removes a previous assignment.

## Attributes

* `add_no_hitters`, default `False`

    Default value for the `add_no_hitters` argument when initializing `Game`, `Player`, and
    `Team` objects.

* `dev_alerts`, default `False`

    Whether to print alerts meant for brlib developers.

* `max_retries`, default `2`

    Number of retries to attempt on failed requests.

* `pb_color`, default `"#cccccc"`

    The color of the progress bar. The value is passed to the tqdm `colour` argument. For more,
    read the tqdm [docs](https://tqdm.github.io/docs/tqdm).

* `pb_disable`, default `False`

    Whether to disable the progress bar.

* `pb_format`, default `"{percentage:3.2f}%|{bar}{r_bar}"`

    The format of the progress bar. The value is passed to the tqdm `bar_format` argument. For
    more, read the tqdm [docs](https://tqdm.github.io/docs/tqdm).

* `print_pages`, default `False`

    Whether to print descriptions of visited pages.

* `quiet`, default `False`

    Whether to mute most printed messages.

* `request_buffer`, default `2.035`

    Buffer, in seconds, between requests. Necessary to obey Baseball Reference's [rate
    limit](https://www.sports-reference.com/429.html).

* `timeout_limit`, default `10`

    Timeout parameter for requests.

* `update_team_names`, default `False`

    Default value for the `update_team_names` argument when initializing `Game` and `Team`
    objects.

* `update_venue_names`, default `False`

    Default value for the `update_venue_names` argument when initializing `Game` and `Team`
    objects.

* `validate_ids`, default `True`

    Default value for the `validate_ids` argument when initializing `Game`, `Player`, and `Team`
    objects, and when calling `get_games`, `get_players`, and `get_teams`.

## Examples

Read the value of an option:

```
>>> br.options.max_retries
2
```

Change an option's value for the duration of the session:

```
>>> br.options.pb_disable = True
>>> br.options.pb_disable
True
```

Remove the assigned value:

```
>>> br.options.print_pages = True
>>> br.options.print_pages
True
>>> br.options.print_pages = None
>>> br.options.print_pages
False
```

## Methods

* [`options.clear_cache`](https://github.com/john-bieren/brlib/wiki/options.clear_cache)
* [`options.clear_preferences`](https://github.com/john-bieren/brlib/wiki/options.clear_preferences)
* [`options.set_preference`](https://github.com/john-bieren/brlib/wiki/options.set_preference)
