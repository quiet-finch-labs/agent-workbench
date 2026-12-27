# agent-workbench

Public test workbench for delegating coding tasks to GitHub Actions + DeepSeek.

- Trigger: Actions → **delegate** → Run workflow → `task`
- The agent runs on a fresh GitHub-hosted Ubuntu VM and may edit files.
- Changes are opened as a pull request; the agent's final message is uploaded as the `result` artifact for 1 day.
- Do not put secrets or private code in this repository.
