# WB Academy app

The texts of the WB Academy app for Android and iPhone, one file per language:

| File | Language |
|---|---|
| `app_en.arb` | English, for reference |
| `app_bo.arb` | Tibetan |
| `app_zh.arb` | Traditional Chinese (Hong Kong) |
| `app_vi.arb` | Vietnamese |

## To change a translation

1. Change the text to the right of the `:`. Leave the name on the left as it is.
2. Keep everything in `{ }` exactly as it is, such as `{courseName}`. The app fills it in. You may move it within the sentence.
3. In texts with `{count, plural, other{...}}`, change only the words inside the inner brackets.

Learners see the change in the next version of the app.

## To add a missing translation

Copy the line from `app_en.arb` into the language's file and translate it. If a text isn't in a language's file, the app shows it in English. Don't add an empty text, because the app would show nothing.

The English texts are written in the app. To change one, change it there first.

## Where the texts come from

Most texts come from the [Open edX mobile apps](https://github.com/openedx/openedx-translations/tree/bc8293c97bb5cbd4fbf6bd5b90febe5d167cce7c/translations), translated by the Open edX community and shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). We changed the file format, the names and some of the texts, and added our own. This folder is under the same licence.
