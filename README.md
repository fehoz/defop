# defop

Need heading toc for Markdown files without pulling in a framework? defop does that one job in plain TypeScript.

defop: compact md utility for heading toc (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: HTML blocks inside Markdown switch the parser into a different mode, and fenced code blocks can use backticks or tildes, and the fence length matters.

## Usage

```sh
npx defop input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/defop
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
defop: file 1: fix - HTML blocks inside Markdown switch the parser into a differe
defop: file 2: fix - fenced code blocks can use backticks or tildes, and the fenc
defop: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
defop: file 4: ok - setext headings (underlined with === or ---) are easy to mis
defop: file 5: warn - heading anchors differ between renderers when titles contain
defop: file 6: fix - trailing double spaces create hard line breaks that editors 
defop: file 7: ok - HTML blocks inside Markdown switch the parser into a differe
defop: file 8: ok - fenced code blocks can use backticks or tildes, and the fenc
defop: file 9: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- unreleased: initial version.
