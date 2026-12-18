# Writing a recipe

A recipe is a new block made of blocks that already exist. It is one YAML file, with no code
and no new tool, and it touches nothing outside `recipes/`. Once it's in, people use it exactly
like any other utility: `cw search` finds it, `cw run` runs it, and other recipes can use it as
a step.

Worked example: `recipes/image/effect/vintage-print.yaml`. The format itself is in
[spec/formats/recipe.md](../../spec/formats/recipe.md).

## 0. Ask first: is it a thing a person would name?
A good recipe is an operation someone would ask for by name: "vintage print", "logo from a
photo", "retro avatar". Two steps that nobody would name together are better left as two
steps. Check it doesn't exist yet:

```bash
bin/cw search vintage            # by words
bin/cw search --in Image --out Vector   # by what goes in and comes out
```

## 1. Find your steps
List the blocks you want to chain, and look at each one's settings:

```bash
bin/cw search --in Image
bin/cw describe image.adjust.posterize
```
`describe` ends with the line to paste into a chain, such as `- adjust.posterize: { bits: 3 }`.
Recipes can be steps too (`cw describe image.effect.vintage-print`).

If a step you need doesn't exist yet, that's a new utility, not a recipe. See
[adding-a-provider.md](adding-a-provider.md).

## 2. Choose its name, which is also its path
The name is `<domain>.<group>.<name>` and the file lives at the same path under `recipes/`:

| Name | File |
|---|---|
| `image.effect.vintage-print` | `recipes/image/effect/vintage-print.yaml` |
| `image.logo.from-photo` | `recipes/image/logo/from-photo.yaml` |

The domain is the type of the main input (`image` for an Image). The registry rejects a
recipe whose `recipe:` line doesn't match its path.

## 3. Write the file
```yaml
recipe: image.effect.vintage-print
version: 1.0.0
summary: Black and white, flattened tones and a soft edge, like an old printed photo.
input: Image
output: Image
steps:
  - adjust.grayscale
  - adjust.posterize: { bits: 3 }
  - filter.blur:      { radius: 0.6 }
```

| Field | What to write |
|---|---|
| `recipe` | its name, matching the path |
| `version` | start at `1.0.0` |
| `summary` | one plain sentence; it's what `cw search` shows |
| `input` / `output` | the type going in and coming out (`Image`, `Vector`, `Data`) |
| `steps` | a list: each step's output feeds the next step's input |

Writing steps:
- **No settings:** just the name, `- adjust.grayscale`.
- **With settings:** `- filter.blur: { radius: 4 }`. Leave out a setting to use its default.
- **Short names** (`filter.blur`) are looked up in the domain of the type flowing at that
  point, so after `vectorize.trace` the next short name is looked up among `vector.*` blocks.
- **Full names** (`image.filter.blur`) always work, and can be pinned to a major version:
  `image.filter.blur@1`.
- **A recipe as a step** works like any other step (`- effect.vintage-print`), but takes no
  settings.

## 4. Keep it about what, never which tool
Don't name a tool anywhere in the file, not even in a comment. Write `filter.blur`, never the
library that does the blurring. `tools/validate.py` searches the whole file and fails if it
finds a tool's name. This is what lets a tool be replaced later without touching your recipe.

## 5. Try it
```bash
bin/cw plan recipes/image/effect/vintage-print.yaml examples/landscape.png   # what will happen
bin/cw run  recipes/image/effect/vintage-print.yaml examples/landscape.png -o out.png
bin/cw search vintage                                                        # it's a block now
```
`cw run` takes several files at once (`photos/*.png -o out/`) and runs the whole recipe once
per file.

## 6. Check it, then open a pull request
```bash
.venv/bin/python tools/validate.py                 # every recipe compiles; no tool names
.venv/bin/python -m unittest discover -s tests
```
A recipe changes no other file. You don't need to update the README or PIONEERS.md: credits
come from tools, and a recipe adds none.

## When it doesn't compile
Every error says where it happened (`recipe › step 2 (filter.blur)`) and what to do about it.

| Error | Cause | Fix |
|---|---|---|
| `block.unknown` | the step's name doesn't exist for the type flowing at that point (often a typo) | use one of the names it suggests, or check `cw search` |
| `wire.type-mismatch` | a step expects a different type, e.g. `filter.blur` after `vectorize.trace` | reorder the steps, or add the converter it suggests |
| `setting.unknown` | the block has no setting by that name | use the ones it lists as available |
| `setting.invalid` | the value is the wrong kind or out of range | it gives an example of a valid value |
| `block.version` | a pin like `@2` doesn't match the block's major version | use the pin it suggests |
| `recipe.output-mismatch` | the last step produces a different type than `output` | fix the last step or `output` |
| `recipe.no-settings` | settings given to a step that is itself a recipe | remove them |
| `recipe.cycle` | a recipe contains itself, directly or through another recipe | remove the circular step |

## What this version doesn't do yet
- **Steps as a map (graphs)**: branches and several inputs are designed
  ([ARCHITECTURE.md §7](../ARCHITECTURE.md)) but only chains run today.
- **Recipe settings**: a recipe can't expose its own settings yet. Pick good values inside
  the file; anyone who needs different ones can run the single blocks with flags.
- **Levels** aren't something you write. `cw search` shows `L2`, `L3` and so on, computed
  from how deeply blocks nest.
