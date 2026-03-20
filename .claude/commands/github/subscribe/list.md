---
description: List GitHub repositories you are subscribed to (watching)
---

## Workflow

1. Check if `gh` CLI is available by running `gh --version`.
   - If not available, instruct the user to install and authorize GitHub CLI first: https://cli.github.com/
2. Run `gh api /user/subscriptions --paginate` to fetch all watched repositories.
3. Sort results alphabetically by full repository name using `jq '[.[] | {full_name, private, description}] | sort_by(.full_name)'`.
4. Format and display the results as a table with the following columns:
   - **Repository** (full name with link)
   - **Visibility** (public/private)
   - **Description**
5. Show a summary count at the end (e.g., "Watching X repositories").

## Notes

- Requires `gh` CLI to be installed and authenticated.
- If the user is not watching any repositories, display a friendly message indicating that.
- If `gh` command is not available, instruct the user to install and authorize GitHub CLI first.
