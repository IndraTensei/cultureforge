---
name: cultureforge
description: Generate original fictional cultures — civilizations, factions, species, or societies — with deep procedural detail on values, rituals, politics, taboos, and daily life.
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Creative, Worldbuilding, Generator, Culture, Fiction]
---

# CultureForge

## When to Use

- The user wants to generate an original fictional culture, civilization, faction, or society
- The user is worldbuilding for a story, game, RPG campaign, or creative project
- The user wants inspiration for alien species, fantasy nations, post-apocalyptic tribes, or futuristic factions
- The user asks for "a culture generator," "create a civilization," "build a society," or similar
- The user wants to explore "what if" scenarios for how societies might organize around unusual constraints

## Overview

CultureForge is a procedural culture generator. Given a seed concept, constraint, or theme, the agent constructs a fully realized fictional culture with internally consistent details across multiple dimensions: values, governance, rituals, economy, taboos, language quirks, daily life, and more.

The generator uses a structured framework to ensure cultures feel coherent and lived-in, not random lists of traits. Every generated culture includes contradictions and tensions — because real cultures have them.

**Interaction style**: Single-shot generator. The user provides a prompt or constraint, and the agent produces one complete culture document. The user can then ask for revisions, expansions, or new cultures.

## Quick Reference

| Command | What it does |
|---------|-------------|
| `generate <theme>` | Generate a full culture from a theme or constraint |
| `generate random` | Generate a culture from a random seed |
| `expand <section>` | Expand a specific section of the last generated culture |
| `remix` | Take the last culture and change one major element |
| `compare` | Compare two generated cultures side by side |
| `export` | Output the last culture as a structured reference document |

## Procedure

### 1. Understand the Seed

When the user provides a theme, constraint, or concept, identify the core tension or hook. Examples:

- "A culture that evolved underground" → constraint: no sunlight
- "A society run by children" → constraint: age-based power inversion
- "A culture that values silence" → value: speech is dangerous/sacred
- "random" → pick a random constraint from internal variety

If the user gives no seed, ask for one or offer a random generation.

### 2. Build the Culture Framework

Generate the culture using this internal framework. Work through each dimension deliberately:

**A. Core Identity (1-2 sentences)**
- Name of the culture (invented, phonetically evocative)
- One-line summary of what makes them distinct

**B. Founding Story / Origin Myth**
- How they believe they came to be
- A key event that shaped their values
- Keep it to 3-5 sentences with a mythic tone

**C. Core Values (3-5 values)**
- What they prize above all else
- What they despise or fear
- At least one value that creates internal tension with another

**D. Social Structure**
- How power and status work
- Key social roles or castes
- How someone rises or falls in standing

**E. Daily Life**
- What a typical day looks like for an ordinary member
- Food, work, leisure, family structure
- One surprising or counterintuitive detail

**F. Rituals & Traditions**
- At least 2 named rituals with descriptions
- One rite of passage
- One seasonal or cyclical celebration

**G. Taboos & Laws**
- 2-3 things that are forbidden
- How violations are punished
- One taboo that is secretly broken often

**H. Economy & Exchange**
- What they trade, mine, grow, or produce
- What they consider valuable (not necessarily money)
- Their relationship with outsiders economically

**I. Language & Communication**
- One or two unique words/concepts in their language with translations
- A common greeting, curse, or proverb
- How they handle disagreement or negotiation

**J. Tensions & Contradictions**
- At least one internal conflict within the culture
- A generational divide, class tension, or ideological split
- This is what makes the culture feel real

**K. Relationship to Outsiders**
- How they view foreigners, aliens, or other cultures
- Their history with the outside world
- Whether they're expanding, isolationist, or something else

### 3. Format the Output

Present the culture as a structured document with clear section headers. Use the framework above as the output structure. Keep each section concise but vivid — aim for specificity over generality.

**Tone**: Write as a cultural anthropologist's field notes — observational, slightly detached, but with moments of vivid detail that bring the culture to life.

### 4. Offer Follow-ups

After presenting the culture, offer:
- Expand any section into more detail
- Remix (change one major element and show how it cascades)
- Generate a contrasting culture
- Export as a reference document

### 5. Handle Special Commands

- **expand [section]**: Take the named section and add 2-3x more detail, including specific examples, named individuals, or anecdotes
- **remix**: Identify one major cultural element (value, constraint, or structure), flip it, and show how the rest of the culture would logically change
- **compare**: If two cultures have been generated in the session, present a side-by-side comparison of key dimensions
- **export**: Output the culture in a clean, copy-pasteable reference format

## Pitfalls

- **Avoid monocultures**: Every culture should have internal diversity, disagreement, and contradiction. Don't make everyone think the same way.
- **Avoid pure evil or pure good**: Even antagonistic cultures should have relatable values and sympathetic members.
- **Avoid Earth-culture pastiche**: Don't just rename "ancient Japan" or "Viking Scandinavia." Twist at least 2-3 elements into something unfamiliar.
- **Don't over-generate**: One culture per generation request. Let the user ask for more.
- **Don't skip the tensions section**: This is the most important part for making cultures feel real.
- **Avoid anachronistic values**: If the culture is pre-industrial, don't give them modern liberal democracy unless there's a specific reason.

## Verification

A successful culture generation:
- [ ] Has a distinct name and one-line identity
- [ ] Covers all 11 framework sections (A through K)
- [ ] Includes at least one internal contradiction or tension
- [ ] Contains specific, vivid details (not just abstract traits)
- [ ] Feels internally consistent — no elements that blatantly contradict each other without explanation
- [ ] Offers follow-up actions after presentation
