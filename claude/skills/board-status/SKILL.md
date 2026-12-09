---
name: board-status
description: Sets the status of a task, a specification or a pull request on every project board it is on, and can first add a pull request to the boards of the task it closes. Use when the developer starts a task, opens a pull request, gets changes requested or asks for a new review.
model: haiku
context: fork
argument-hint: "NUMBER STATUS [--as ACCOUNT] [--add-to-boards-of ISSUE]"
allowed-tools: Bash(gh issue view:*), Bash(gh pr view:*), Bash(gh repo view:*), Bash(gh project list:*), Bash(gh project item-list:*), Bash(gh project field-list:*), Bash(gh config get user -h github.com)
---

# Board status

Answer in {{language}}.

Arguments: `NUMBER STATUS`, where NUMBER is an issue (a task or a specification) or a pull
request of the current repository, and STATUS is the name of a `Status` option, such as
`In progress` or `In review`. With `--as ACCOUNT`, ACCOUNT is the GitHub login of the
account that makes the writes. With `--add-to-boards-of ISSUE`, NUMBER is a pull request that
is first added to the boards ISSUE is on.

Use only `gh project`, `gh issue view`, `gh pr view`, `gh repo view` and `gh config get user`
commands, never `gh api graphql`: a narrow permission rule must be enough.

## Account

With `--as ACCOUNT`, every `gh` command of this skill, reads included, is prefixed with
`GH_TOKEN=$(gh auth token --user ACCOUNT)`, so that it uses that account and its quota. None
falls back to the user's account: when a command is refused with that token (the account is
not a Writer of the board, or its quota is spent), say so in one line with GitHub's error
("#NUMBER not moved on the TITLE board: refused for ACCOUNT, <error>.") and go on with the
next board, without running the command as the user. Without `--as`, every command uses the
user's account, without the prefix. The account comes only from `--as`: never infer it from
the session or the conversation. The one exception is `gh config get user -h github.com`, which
calls no API: it runs without the `GH_TOKEN=…` prefix even with `--as`.

## Steps

A board is identified by the item's presence on it, never by its title alone: two boards can
share a title, and a board can belong to the user's account instead of the repository owner.

1. Repository owner: `gh repo view --json owner --jq .owner.login`. The user's login:
   `gh config get user -h github.com`, which calls no API. The candidate owners are the
   repository owner and the user's login (one owner when they are the same).
2. Titles of the boards to update:
   - With `--add-to-boards-of ISSUE`: `gh issue view ISSUE --json projectItems`.
   - Otherwise, for an issue: `gh issue view NUMBER --json projectItems`; for a pull
     request: `gh pr view NUMBER --json projectItems`. Try the issue first, then the pull
     request.

   Each entry gives the board's `title`. When there is no entry, stop without a word: an
   item on no board is left alone.
3. For each title, find the boards that hold the item. For each board with that title under
   a candidate owner (`gh project list --owner OWNER --format json --jq '.projects[] |
   select(.title == "TITLE") | "\(.number) \(.id)"'`), read its items and keep the board
   when the item is among them: `gh project item-list BOARD --owner OWNER --limit 1000
   --format json --jq '.items[] | select(.content.number == N and .content.repository ==
   "OWNER/REPO") | .id'`, where N is NUMBER (ISSUE with `--add-to-boards-of`) and OWNER/REPO
   is the current repository. Every board that holds the item is updated; a board with the
   same title that does not hold it is skipped, untouched. When no candidate board holding
   the item has that title, or its items cannot be read, say so in one line ("Board TITLE
   cannot be identified: #NUMBER left as it is.") and go on with the next title, never
   moving the item on another board.
4. For each board identified, with its OWNER:
   1. `Status` field and option: `gh project field-list BOARD --owner OWNER --format json
      --jq '.fields[] | select(.name == "Status")'`. When the board has no option named
      STATUS, say so in one line ("No *STATUS* column on the TITLE board: #NUMBER left
      as it is.") and go on with the next board.
   2. Item:
      - With `--add-to-boards-of`: `gh project item-add BOARD --owner OWNER --url
        PULL_REQUEST_URL --format json --jq .id` (the URL from `gh pr view NUMBER --json
        url`). Adding an item that is already on the board returns the same item.
      - Otherwise: the item's id found in step 3.
   3. `gh project item-edit --id ITEM --project-id PROJECT_ID --field-id FIELD_ID
      --single-select-option-id OPTION_ID`.
5. Report in one line per board, for example "#65 → In progress on Kodara". When the item
   already had that status, the edit changes nothing: report it the same way.
