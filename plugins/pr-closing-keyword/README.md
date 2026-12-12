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

The hook is a reminder. It never refuses a command: when it doubts, it
asks you, and you decide. A pull request that closes no issue can be what
you want.

| The command | The hook |
|---|---|
| Creates a pull request whose body has a closing keyword | Says nothing |
| Creates a pull request whose body has no closing keyword | Asks you |
| Gives a body that the hook cannot read | Asks you |
| Gives a body file whose path holds a `$`, a backtick, or a leading `~` | Asks you, and says that the shell may expand the path |
| Contains the words `gh pr create` and has no body option | Says nothing |

The hook reads the body from `--body "<text>"`, from `--body-file -` with a
heredoc on the same line, and from `--body-file <path>` when the path is
written out literally and the file exists. A pull request created with
`--fill`, a template, or an editor is not checked.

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
