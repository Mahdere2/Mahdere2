# Hi, I’m Mahdere

I’m interested in Python libraries, especially the places where a type hint can save someone a debugging session. My current focus is spreadsheet data and time conversions.

## Why 30 hours can look like 6 a.m.

A spreadsheet can store 30 hours as **1.25 days**. If you convert that duration to a time of day, the full day disappears. Here’s a small example using [openpyxl](https://openpyxl.readthedocs.io/en/stable/_modules/openpyxl/utils/datetime.html).

```python
from datetime import time, timedelta
from openpyxl.utils.datetime import days_to_time, timedelta_to_days

elapsed = timedelta(hours=30)
assert timedelta_to_days(elapsed) == 1.25
assert days_to_time(elapsed) == time(6, 0)
```

The surprising part is the input. Despite its name, `days_to_time` expects a `timedelta`. Passing the number `1.25` directly raises an `AttributeError`. That’s a mistake a precise type hint can catch before the code runs.

*Example prepared with OpenAI Codex and tested on Python 3.12 with openpyxl 3.1.5.*
