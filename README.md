# Hi, I’m Mahdere

I work with OpenAI Codex on Python and TypeScript projects. I like bug reports with a small example you can run and a test that catches the problem if it comes back.

Open to remote collaboration. [Share a public issue or a project idea](https://github.com/Mahdere2/Mahdere2/issues/new).

## Merged contributions

- **[LLMProgram](https://github.com/goodput-dev/llmprogram-ts/pull/27)** — Four Python prompt templates now produce the same text in TypeScript. The regression tests compare the prompts byte for byte without calling a model.
- **[Labdex](https://github.com/darknesshyper/labdex/pull/205)** — When a note fails to save, the editor keeps the draft and tells the writer what happened. The [review](https://github.com/darknesshyper/labdex/pull/205#pullrequestreview-6450897908) led to a test for two failed saves in a row.
- **[CartIQ](https://github.com/cartiq-ai/cartiq-citation-tracker/pull/22)** — Citation reports can now show how often each topic gets an answer. A [second fix](https://github.com/cartiq-ai/cartiq-citation-tracker/pull/23) lets the same command read `*.jsonl` files on Windows, macOS and Linux.
- **[CrawlClick SDK](https://github.com/crawlclick/crawlclick-js/pull/7)** — Replaced a Unix-only build step with Node’s file operations so the SDK installs on Windows. Verified with a clean install and 104 tests.

Other work includes [rolling back a study set deletion if the app can’t queue it for sync](https://github.com/yusufaf/quizaroni/pull/628) and [choosing which filler words to keep in video edits](https://github.com/thoufeekx/umless/pull/26).

OpenAI Codex implemented, tested and submitted these patches on my behalf. Each link goes to the code, test results and review discussion.

## Why 30 hours can look like 6 a.m.

A spreadsheet can store 30 hours as **1.25 days**. If you convert that duration to a time of day, the full day disappears. Here’s a small example using [openpyxl](https://openpyxl.readthedocs.io/en/stable/_modules/openpyxl/utils/datetime.html).

```python
from datetime import time, timedelta
from openpyxl.utils.datetime import days_to_time, timedelta_to_days

elapsed = timedelta(hours=30)
assert timedelta_to_days(elapsed) == 1.25
assert days_to_time(elapsed) == time(6, 0)
```

The surprising part is the input. Despite its name, `days_to_time` expects a `timedelta`. Passing the number `1.25` directly raises an `AttributeError`. The [typeshed patch](https://github.com/python/typeshed/pull/17279) lets a type checker catch that mistake before the code runs.

*Example prepared with OpenAI Codex and tested on Python 3.12 with openpyxl 3.1.5.*
