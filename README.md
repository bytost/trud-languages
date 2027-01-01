# trud: languages

The texts of trud, an indoor cycling and strength trainer for Android, in other languages than English. trud itself has only English; a phone fetches one file from here
when its language is chosen in trud's Settings, and works without a network from then on.

| File | |
|---|---|
| `index.json` | What trud can offer. Made by a tool, not by hand. |
| `sk.json` | Slovak |
| `template.json` | All texts in English: where a new language begins. |
| Release `speech-1` | The model for trud's spoken commands, which are English in every language: Vosk's `vosk-model-small-en-us-0.15`, unchanged, by Alpha Cephei, licence Apache 2.0 ([alphacephei.com/vosk/models](https://alphacephei.com/vosk/models)). |

## A new language

Copy `template.json` to the language's two-letter code (`de.json`) and translate what stands behind the colons. Whatever is left out stays English, so a half-finished file is useful too.
Propose it as a pull request or send it as an issue. Plain words, please: most texts are read from a handlebar or a mat.

- **Head:** `code` ("de"), `name` in the language itself ("Deutsch"), `english` ("German"), `decimal` ("," or "."), `letters`: those that English doesn't have; by them trud knows that a plan's text is
  in this language and may be read out by its voice.
- **Gaps:** `{0}`, `{1}` are filled by trud, in any order.
- **Words that depend on a number:** `{0, plural, =1{one ride} one{# ride} few{# rides} other{# rides}}`. `#` is the number, `=1` only this number, `other` has to be there. Which number takes which form is
  in the head: `"plurals": {"one": "1", "few": "2-4"}`, for Polish `{"one": "1", "few": "%10=2-4 & %100!=12-14"}` (the last digit is 2 to 4, but the last two aren't 12 to 14).
- **Behind `##`** in a key is a remark that is never shown: `Next##key` is the word on a key, `Next: ` is said before the next exercise, `repeats##large` stands under a large number, `{0} repeats##said` is only spoken.
- **Blanks** at the beginning and the end belong to the text.
- **"Say done when you have finished."** is spoken: write *done* so that the voice of your language says it as in English (Slovak has "dan").
- **`exercises`**: as many `steps` as in English, in short sentences; they are read out.
