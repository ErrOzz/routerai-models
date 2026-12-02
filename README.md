# routerai-models

An [OpenCode](https://opencode.ai) skill that keeps the [RouterAI](https://routerai.ru) models in your OpenCode config correct and up to date. Ask the agent to add a model, refresh prices and capabilities, remove unused models, or find a model by price.

The model list comes from the public RouterAI API (`https://routerai.ru/api/v1/models`, no key needed). A small read-only Python script turns an API entry into a ready config entry. The agent then edits your config with small, exact edits, so settings written by the OpenCode desktop app or the CLI (MCP servers, agents) stay untouched.

## Requirements

- OpenCode 2.x
- Python 3.8 or newer (standard library only; on Windows `py -3` also works)
- git, to install and update the skill

## Install

Clone the repository into the global skills folder. The folder name must be `routerai-models`:

```
git clone https://github.com/ErrOzz/routerai-models.git ~/.config/opencode/skills/routerai-models
```

On Windows the folder is `%USERPROFILE%\.config\opencode\skills\routerai-models`.

## Update

```
git -C ~/.config/opencode/skills/routerai-models pull --ff-only
```

## API key

The skill never reads or asks for your key. Save it once with OpenCode itself, in your own terminal (the input is hidden):

```
opencode auth login routerai --method key
```

Use your provider id if it is not `routerai`. Check with `opencode auth list`.

## What it does

| Request | Result |
|---|---|
| "Find a cheap model with 1M context" | `search` table: id, context, price, input types (several queries at once: `search luna "gemini carbon"`) |
| "Add openai/gpt-6-luna" | New entry in your `models` block, in the right place |
| "Update all models" | Names (with prices), context, capabilities refreshed; models reordered |
| "Remove gemini-4-argon" | Entry deleted, leftover references to it reported |

Details worth knowing:

- Prices from the API are rubles per single token. The script shows rubles per 1M tokens. The model name in the config carries the price as `input/output ₽`.
- Models are grouped by vendor (alphabetical), and inside a group sorted by input price, highest first, unless you ask for a different order.
- `pdf` is added to the input types of every model. Other input types (`image`, `audio`, `video`, `file`) are kept only when the API lists them.
- The `pro` variant (`reasoning.mode = "pro"`) is added only when the API has a sibling model with the same id plus `-pro`. The agent asks before adding it to an existing entry.
- Anthropic models get `compatibility.cacheFormat = "anthropic"`.
- The output limit (`limit.output`, default 32000) and reasoning effort levels are not in the API; they are your choice and are never overwritten on update.

## Permissions (optional)

The helper script only reads (one HTTP GET) and prints text. OpenCode does not let a skill pre-approve its own scripts: loading a skill and running shell commands are separate permissions. Without extra rules OpenCode asks for confirmation each time the agent runs the script. That works, but it is noisy.

To skip the prompt, add two narrow rules to the `permissions` list of your OpenCode config. The last matching rule wins, so they must come after any broader `shell` rule:

```jsonc
{ "action": "shell", "resource": "python */skills/routerai-models/scripts/routerai.py *", "effect": "allow" },
{ "action": "shell", "resource": "py -3 */skills/routerai-models/scripts/routerai.py *", "effect": "allow" }
```

If you use a managed system policy with a broad `shell` rule, put them in the machine-local additions file that loads last. Check once that the prompt really disappears: the match depends on how the agent writes the command (slashes, quoting). If it still asks, copy the pattern from the prompt text.

Do not replace these rules with `python *`: that would approve any Python command.

## Layout

```
SKILL.md              instructions for the agent
scripts/routerai.py   read-only helper: search / show / snippet
```

Run the script by hand to see what the agent sees:

```
python scripts/routerai.py search luna
python scripts/routerai.py snippet openai/gpt-6-luna
```
