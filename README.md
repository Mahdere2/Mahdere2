# Hi, I’m Mahdere

I’m interested in Python, TypeScript and the little details that make tools easier to use. I like examples that show what went wrong and a test that catches it the next time.

## Selected pull requests

- [Python typeshed · Excel time conversions](https://github.com/python/typeshed/pull/17279) — Catch a number passed where openpyxl expects a duration. Checked with mypy, Pyright and 384 comparisons against the library.
- [Umless · Filler words in video edits](https://github.com/thoufeekx/umless/pull/26) — Keep “um” while cutting “uh”, or choose a custom list. Tested with a real recording and an exported video.
- [LLMProgram · Python and TypeScript templates](https://github.com/goodput-dev/llmprogram-ts/pull/27) — Check that four Python examples produce the same prompt in TypeScript before a model is called.

OpenAI Codex implemented, tested and submitted these patches on my behalf. Each link includes the changes, test results and current review status.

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
