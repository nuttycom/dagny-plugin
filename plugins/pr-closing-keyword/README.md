# pr-closing-keyword plugin for Claude Code

A [Claude Code](https://claude.com/claude-code) plugin with one hook. Before
Claude runs `gh pr create`, the hook checks that the body of the pull
request has a closing keyword: `Fixes #N`, `Closes #N`, or `Resolves #N`.
When GitHub merges such a pull request, it closes the issue that the
keyword names.

The hook does not depend on Dagny. It lives in the same marketplace as the
[dagny plugin](../../README.md), but the dagny plugin does not include it:
install it only if you want the check.

## What the hook does

| The command | The hook |
|---|---|
| Creates a pull request whose body has a closing keyword | Says nothing |
| Creates a pull request whose body has no closing keyword | Refuses it |
| Gives a body that the hook cannot read | Asks you |

The hook reads the body from `--body "<text>"`, from `--body-file -` with a
heredoc on the same line, and from `--body-file <path>` when the path is
written out literally and the file exists.

## Requirements

- Claude Code.
- `jq` on your `PATH`.

## Installation

Add the marketplace, if you have not already, then install the plugin. In
a Claude Code session:

```
/plugin marketplace add nuttycom/dagny-plugin
/plugin install pr-closing-keyword@dagny-plugin
```

Or from a shell:

```sh
claude plugin marketplace add nuttycom/dagny-plugin
claude plugin install pr-closing-keyword@dagny-plugin
```

Restart Claude Code. To turn the check off, disable or uninstall the
plugin.

## Tests

```sh
bash tests/check-pr-fixes-keyword.test.sh
```

## License

MIT. See [LICENSE](../../LICENSE).
