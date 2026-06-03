Indicates whether you can connect to Baseball Reference. Raised exceptions are caught and
printed.

## Parameters

None

## Returns

bool

## Examples

Ensure that you can connect to Baseball Reference:

```
>>> br.test_connection()
True
```

Test for 429 errors:

```
>>> br.test_connection()
ConnectionRefusedError: rate limit exceeded, Baseball Reference access temporarily blocked (429 error)
False
```
