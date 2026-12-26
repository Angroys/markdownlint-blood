# markdownlint-blood: a markdownlint alternative in Blood for linting Markdown files

markdownlint-blood is an independent port of [markdownlint](https://github.com/DavidAnson/markdownlint) 0.42.2 and [markdownlint-cli](https://github.com/igorshubovych/markdownlint-cli) 0.50.1 written in [Blood](https://github.com/anomalyco/blood) for linting and fixing Markdown files. It supports all 53 rules, reads the same JSONC, TOML, and YAML configurations, and applies the same fixes without needing Node. This is an independent port, not the markdownlint project. Blood is pre-alpha, and so is this tool.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

With Blood 0.0.23, in this folder:

```sh
blood build mdlint.main.main -o markdownlint-blood
blood test
```

## Use

```sh
markdownlint-blood .                          # every .md and .markdown file below this folder
markdownlint-blood --fix 'docs/**/*.md'       # fix what can be fixed, then print the rest
markdownlint-blood -c my-config.yaml -j a.md  # another configuration, JSON output
markdownlint-blood --disable MD013 MD033 -- a.md
cat a.md | markdownlint-blood --stdin
```

The configuration is the first of `.markdownlint.jsonc`, `.markdownlint.json`, `.markdownlint.yaml` and
`.markdownlint.yml` in this folder, over any `.markdownlintrc`. Files in `.markdownlintignore` are left out.

```yaml
default: true
line-length: {line_length: 100, tables: false}
MD033: {allowed_elements: [br]}
MD041: warning
```

Comments such as `<!-- markdownlint-disable MD013 -->`, `enable`, `capture`, `restore`, `disable-line`,
`disable-next-line`, `disable-file`, `enable-file` and `configure-file` work.

Messages go to standard error. The exit code is 1 for problems, 2 if the output file cannot be written, 4 for a
file or configuration that cannot be read, else 0.

## What works

- All 53 rules of markdownlint with their options, severities, aliases and tags, and all fixes.
- Its Markdown: CommonMark with tables, footnotes, literal links, math and directives.
- Configuration in JSON with comments, TOML and YAML, with `extends`, `--configPointer`, `--enable` and `--disable`.
- Files, folders and patterns, `--ignore`, `--ignore-path`, `--dot`, `--stdin`, `--json`, `--output` and `--quiet`.

## What is missing or different

- Rules and configurations in JavaScript, `extends` with an npm package, and `markdownlint_*` environment variables.
- Patterns support `*`, `**`, `?`, `[a-z]` and `{a,b}`, not `+(a|b)` and the like.
- Regular expressions in options use Blood's `regex` package, which has no lookaround or backreferences.
- Configurations that cannot be parsed and unexpected errors give a one-line message, not three parsers' messages
  or a stack trace. `--version` prints this tool's version.
- After a `markdownlint-` comment without its `-->`, the original can miss a comment on the next line. This does not.
- File names and messages outside ASCII may sort differently.
- `MD054` checks only roughly whether an address is a valid URL.
- In rare documents that end in spaces inside an unclosed code block of a list, the last line can differ.

## Measured

Apple silicon Mac, busy with other work, so times are approximate; the middle of three runs, with `--quiet`.

| Input | markdownlint-cli (Node 26) | markdownlint-blood |
| --- | --- | --- |
| Start (`--version`) | 0.11 s, 67 MB | under 0.01 s, 2 MB |
| 3 KB file | 0.13 s, 76 MB | under 0.01 s, 3 MB |
| 125 KB file | 0.65 s, 195 MB | 0.01 s, 7 MB |
| 1.5 MB file | 4.6 s, 687 MB | 0.09 s, 35 MB |
| 4.3 MB file | 13 s, 1517 MB | 0.26 s, 93 MB |
| 566 files, 4.4 MB | 5.3 s, 313 MB | 0.28 s, 16 MB |

The program is 2 MB; the original's `node_modules` takes 17 MB, without Node.

Output was compared with the original on 566 real files with five configurations, as text and JSON, and after
`--fix` with three: no difference. On 4,000 generated files with several configurations, a few files differed, all for
the reasons above.

## Questions

### Can markdownlint-blood replace markdownlint and markdownlint-cli?

It implements all 53 rules and matched markdownlint-cli on 566 real Markdown files across five configurations and three `--fix` runs, but Blood is pre-alpha and so is this tool. It does not support custom rules or configs in JavaScript, `extends` with an npm package, `markdownlint_*` environment variables, extended globs like `+(a|b)`, or regex lookaround and backreferences in rule options.

### How fast is markdownlint-blood compared to markdownlint-cli?

In approximate benchmarks measured by this project on an Apple silicon Mac (middle of three runs with `--quiet`, against markdownlint-cli on Node 26), linting 566 files, 4.4 MB took 0.28 s and 16 MB versus 5.3 s and 313 MB. Linting a single 4.3 MB file took 0.26 s and 93 MB versus 13 s and 1517 MB, and the binary is 2 MB compared to 17 MB of `node_modules` without Node.

### Which markdownlint config files and inline comments does markdownlint-blood support?

It reads `.markdownlint.jsonc`, `.markdownlint.json`, `.markdownlint.yaml`, `.markdownlint.yml`, `.markdownlintrc`, TOML configurations, and `.markdownlintignore`. Inline comments such as `markdownlint-disable`, `enable`, `capture`, `restore`, `disable-line`, `disable-next-line`, `disable-file`, `enable-file`, and `configure-file` also work.

## Licence

MIT, see [LICENSE](LICENSE). The rules and messages follow markdownlint by David Anson, the command line follows
markdownlint-cli by Igor Shubovych, and the parser follows micromark by Titus Wormer. The character tables come from
the Unicode Character Database.
