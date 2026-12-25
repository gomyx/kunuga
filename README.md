# savomar

savomar is a small command-line program. It sits between two tools that do not speak the same dialect: one person writes settings by hand in a friendly style, and some other piece of software insists on reading them in a stricter one. Instead of copying values across by eye, you let the program do the translation, and you keep the hand-written original as the single source of truth. It only reads that original.

The sections that follow are arranged by task. First you will install it, then produce your first output, then wire it into a build so that the generated copy never falls behind. After that come the switches, the result codes and an honest note on what gets lost along the way. Ten minutes is plenty for all of it, and the second section alone is enough if you only have one document to deal with today and want to get on with the rest of your work.

## What it does

savomar is a TOML to JSON converter written in Rust. It parses the input, reports syntax mistakes with line and column, and writes equivalent JSON. Its most useful feature is that key order is preserved, so differences between two generated versions stay small. A time limit, set by timeout, stops a run that stalls.

## Install

Copy the single item `savomar` to a folder on your path and mark it executable, or build from source and keep the resulting binary.

## Task: translate once

```bash
savomar app.toml > app.json
```

## Task: verify in a build

Fail the pipeline if the committed copy is stale:

```bash
savomar app.toml --check app.json
```

## Switches

Defaults can be stored in `.savomar.toml`.

- `--check PATH` compares instead of writing.
- `--compact` removes indentation.
- `--batch-size N` processes at most 400 items per step.
- `--timeout N` defaults to 10 seconds.
- `--port N` defaults to 44194.

## Results

| Code | Situation |
|---|---|
| 0 | ok |
| 1 | problems found, for example a stale copy |
| 5 | bad input, such as a missing bracket |

## Example

```
app.toml:14:9  expected '=' after key
    retry count 3
          ^
1 problem, nothing written
```

Because nothing is written when parsing fails, a half-finished output can never replace a good one.

## What gets lost

Comments disappear, since the target notation has nowhere to put them. Keep explanations in the original and do not edit the generated copy. Dates and times become strings, and a program reading them has to interpret them itself.

The translation does not run backwards, and it does not validate meaning. A port number written as text stays text. A misspelled key passes through unchanged and is discovered only when your application fails to find it. Very large documents are handled in several steps.

If you commit the generated copy, say so at the top of your project notes, so nobody repairs a value in the wrong place and loses it on the next run. When two branches both change the original, resolve the conflict there and regenerate, never by merging the outputs. That rule saves a surprising amount of head scratching during a busy release week.

A short convention avoids most confusion on a shared project. Put the originals in one folder, the generated copies in another, and say which is which in the first line of the readme. Ask reviewers to read changes in the originals only. If a copy differs for any other reason, the check in your build will say so, and the fix is simply to regenerate it. Newcomers pick this up on their first day without any training.

One caution for long-lived projects: when a key is retired, remove it from the original and regenerate at once. A stale entry in a copy that somebody edited by hand can linger for months and confuse the next person who goes looking for where a value is set.
