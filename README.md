# council-review

A Claude Code plugin that gets a second (and third) opinion on your code. Different
Claude models review the same change independently and in parallel. Their findings are
then merged, ranked by how many models agree, and checked against the actual code.

## Install

```bash
claude plugin marketplace add usmanships/council-review
claude plugin install council-review@usman-plugins
```

## Use

```
/council-review:council-review                  # your branch and uncommitted changes
/council-review:council-review 123              # a pull request
/council-review:council-review my-branch        # a branch
/council-review:council-review src/auth         # only these paths
/council-review:council-review 123 --three      # add Fable as a third reviewer
```

Or just ask: "council review this PR", or "do a three-model review".

## Models

| Review | Models |
|---|---|
| Default | Sonnet, Opus |
| `--three` | Sonnet, Opus, Fable |

Each reviewer is a separate agent, so a review uses more of your plan than a
single-model one. Fable is opt-in because it may need extra usage credits.

## Where it works

Claude Code only. Each reviewer runs as a separate agent, and the reviewers need `git` and,
for pull requests, the GitHub CLI. Chat and other apps don't have those, so the skill
won't work there.

## What it runs and sends

- Reads your diff with `git` (running `git fetch` first if there is a remote), and for a
  pull request with `gh pr diff` and `gh pr view`.
- Saves the diff to a temporary folder outside your repo, so the reviewers can read it.
- Sends the diff only to the Claude models in your own Claude Code session. It contacts no
  other service, apart from your git remote and GitHub through `git` and `gh`.
- Posts to a pull request with `gh pr comment` only when you ask, and asks you to confirm first.

## Good to know

- The council only reports. It changes code or posts to a PR only if you ask.
- Reviewers are told to be read-only. That is an instruction, not a sandbox.
- Pull request reviews need the [GitHub CLI](https://cli.github.com), signed in.

## License

MIT
