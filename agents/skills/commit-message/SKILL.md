---
name: commit-message
description: Generate a commit message when explicitly requested.
---

Review the current Git diff and write a commit message.

- Use Title Case for the title.
- Leave one blank line after the title.
- Indent each bullet by two spaces.
- Limit every commit-message line to 80 characters, including indentation.
  Keep the title on one line and indent wrapped bullet continuations by four spaces.
- Describe the final changes concisely.
- Return plain text inside a code block to preserve indentation.
- Do not create a Git commit.
