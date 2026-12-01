# codex-agent

This repository contains shared instructions and a reusable skill for Codex. `CODEX_AGENTS.md` provides global preferences through a symlink at `~/.codex/AGENTS.md`. `CODEX_MODEL_INSTRUCTIONS.md` supplies the local replacement for the model's built-in instructions. The `work-with-me` skill is loaded only when you explicitly invoke it.

## Setup

These instructions support Unix-like systems such as macOS and Linux.

### 1. Clone the repository

Clone this repository to the location you want to keep as the source of truth. The examples below use `<repository-path>` as a placeholder for that location.

### 2. Create the global-instructions symlink

Create the Codex directory if needed, then link the shared file as Codex's global `AGENTS.md`:

```sh
mkdir -p "$HOME/.codex"
ln -s "<repository-path>/CODEX_AGENTS.md" "$HOME/.codex/AGENTS.md"
```

If `~/.codex/AGENTS.md` already exists, skip the `ln` command. Do not use `ln -sf`. Keep the existing file or symlink; integrating these shared instructions with it is your responsibility.

Codex does not automatically load the repository's separately named `CODEX_AGENTS.md` file. It loads the linked file through the global `AGENTS.md` path unless a global `AGENTS.override.md` takes precedence.

### 3. Link and configure the model instructions

Link the repository's model instructions into the Codex directory:

```sh
ln -s "<repository-path>/CODEX_MODEL_INSTRUCTIONS.md" "$HOME/.codex/model-instructions.md"
```

If `~/.codex/model-instructions.md` already exists, skip the `ln` command and inspect the existing file or symlink before integrating it. Do not use `ln -sf`.

Add this top-level setting to your existing `~/.codex/config.toml`, before any table headers. Replace `<home-directory>` with your absolute home path, such as `/Users/rhowe` or `/home/ryan`:

```toml
model_instructions_file = "<home-directory>/.codex/model-instructions.md"
```

If the setting already exists, update it rather than adding a duplicate. Preserve the other configuration settings. Codex documents this setting as a replacement for the model's built-in instructions; the linked `AGENTS.md` continues to supply your global preferences. See the [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) and [Codex agent-loop explanation](https://openai.com/index/unrolling-the-codex-agent-loop/).

This override applies to every model using this configuration. The repository copy is a snapshot of the `gpt-6.1-sol` instruction template from Codex client `0.172.0`, cached on December 1, 2026. Its two intentional wording changes make confirmation requests and skill-required pauses include task context without explaining or citing the skill as justification. The automatic approval rejection guidance is preserved.

### 4. Link the personal skill

To make the `work-with-me` workflow available in all projects on this machine, link its directory into the personal skills location:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "<repository-path>/skills/work-with-me" "$HOME/.agents/skills/work-with-me"
```

If `~/.agents/skills/work-with-me` already exists, skip the `ln` command and decide how to integrate it yourself. Do not use `ln -sf`. The skill is configured for explicit invocation only; saying `work with me` in ordinary text does not activate it. Invoke `$work-with-me` in Codex CLI or the IDE extension, or select the skill in the ChatGPT desktop app.

## Verify the setup

If you created the global-instructions symlink, confirm that it points to the repository copy:

```sh
test -L "$HOME/.codex/AGENTS.md"
readlink "$HOME/.codex/AGENTS.md"
```

The second command should print `<repository-path>/CODEX_AGENTS.md` (or the equivalent path you used).

If you configured the model instructions, verify the link and confirm the setting in `~/.codex/config.toml`:

```sh
test -L "$HOME/.codex/model-instructions.md"
readlink "$HOME/.codex/model-instructions.md"
test -r "$HOME/.codex/model-instructions.md"
```

The `readlink` command should print `<repository-path>/CODEX_MODEL_INSTRUCTIONS.md` (or the equivalent path you used), and `model_instructions_file` should point to the link's absolute path.

If you created the skill symlink, confirm that it points to the repository's skill directory:

```sh
test -L "$HOME/.agents/skills/work-with-me"
readlink "$HOME/.agents/skills/work-with-me"
```

Start a new Codex session. Ask it to summarize its global instructions, then check the skill picker (or `/skills` in Codex CLI) for `work-with-me`. To check the workflow, explicitly invoke the skill with a task request and confirm that Codex presents a proposal for approval before editing, with task context and without citing the skill as the reason for requesting approval. File and configuration checks alone do not verify this behavior.

## Update the shared instructions

All three symlinks point directly to the repository. To retrieve changes committed by others:

```sh
cd "<repository-path>"
git pull
```

Start a new Codex session to load the updated instructions and skill.

### Refresh the model-instruction snapshot

Codex updates do not automatically merge changes from the default model instructions into `CODEX_MODEL_INSTRUCTIONS.md`. Review the baseline when updating Codex or changing the configured model.

Use read-only inspection of `~/.codex/models_cache.json` to locate the selected model by its `slug`. For the recorded baseline, the source text is `model_messages.instructions_template`; inspect the current entry rather than assuming that field remains unchanged. Compare the new template with the repository copy, review upstream changes, and retain the two intentional wording changes described above. Normalize trailing whitespace when importing the template, and update the recorded model, client version, and cache date in this README.

The override loads plain text, so inspect any template placeholders and resolve those that the client would normally render. Preserve placeholders that are intentional literal examples, such as plugin and app link syntax. Keep the complete instruction set in the repository file, inspect the final diff, and run `git diff --check`. Verify the behavior in a new session after refreshing it. OpenAI also provides an [example of a local model-instruction override](https://openai.com/index/where-the-goblins-came-from/#the-end-of-the-goblins).

## Remove the symlinks

Before removing the model-instructions link, remove the `model_instructions_file` setting from `~/.codex/config.toml` if it points to that link. This restores the default model instructions for new sessions and avoids leaving the configuration pointing to a missing file.

If you created these symlinks, remove each one only while it still points to this repository. This does not remove the repository files:

```sh
if [ -L "$HOME/.codex/AGENTS.md" ] &&
   [ "$(readlink "$HOME/.codex/AGENTS.md")" = "<repository-path>/CODEX_AGENTS.md" ]; then
  rm "$HOME/.codex/AGENTS.md"
fi
if [ -L "$HOME/.codex/model-instructions.md" ] &&
   [ "$(readlink "$HOME/.codex/model-instructions.md")" = "<repository-path>/CODEX_MODEL_INSTRUCTIONS.md" ]; then
  rm "$HOME/.codex/model-instructions.md"
fi
if [ -L "$HOME/.agents/skills/work-with-me" ] &&
   [ "$(readlink "$HOME/.agents/skills/work-with-me")" = "<repository-path>/skills/work-with-me" ]; then
  rm "$HOME/.agents/skills/work-with-me"
fi
```
