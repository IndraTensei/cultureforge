# CultureForge

> Generate original fictional cultures — civilizations, factions, species, or societies — with deep procedural detail on values, rituals, politics, taboos, and daily life.

## What Is This?

CultureForge is an agent skill that procedurally generates fully realized fictional cultures. Give it a theme, constraint, or "random," and it builds a coherent civilization across 11 dimensions: identity, origin myth, values, social structure, daily life, rituals, taboos, economy, language, internal tensions, and outsider relations.

Every generated culture includes contradictions and tensions — because real cultures have them.

## How It Works

You provide a seed concept. CultureForge builds a complete culture document around it.

```
generate a culture that evolved in zero gravity
generate a society where dreams are considered real memories
generate random
```

After generation, you can:

| Command | Effect |
|---------|--------|
| `generate <theme>` | Create a new culture from a theme |
| `generate random` | Create a culture from a random seed |
| `expand rituals` | Add deeper detail to a specific section |
| `remix` | Flip one major element and cascade the changes |
| `compare` | Compare two generated cultures side by side |
| `export` | Output as a clean reference document |

## Example Output

```
Name: The Velhari
Summary: A zero-gravity culture that maps social hierarchy through orbital distance
         from their station's core.

Founding Story: When the generation ship Meridian fractured, the survivors who
clung to the inner rings received more air. Those pushed to the rim learned to
hold their breath — and their grudges. Three generations later, "close to core"
means "close to power," and the highest insult is to call someone "rim-born."

Core Values:
  - Breath is currency (literally — oxygen rations determine social rank)
  - Stillness is virtue (wasting movement wastes energy)
  - Drift is death (those who lose their grip on the station are gone forever)
...
```

## Use Cases

- **Writers**: Generate cultures for novels, short stories, or screenplays
- **Game Masters**: Build factions for tabletop RPG campaigns
- **Worldbuilders**: Explore "what if" scenarios for how societies organize
- **Educators**: Use as a creative writing or anthropology exercise
- **Game Designers**: Prototype faction identities for strategy or RPG games

## Requirements

- No external dependencies
- No API keys
- Works with any LLM-based agent runtime
- All interaction through text

## Part of Agent Skill Collections

CultureForge is part of the [Agent Skill Collections](https://github.com/IndraTensei/agent-skill-collections) catalog — a curated set of original, interactive agent skills.

## License

MIT License — see [LICENSE](LICENSE) for details.
