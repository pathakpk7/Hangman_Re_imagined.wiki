# Hangman Reimagined

> A modern vocabulary-driven interpretation of the classic Hangman game.

## Overview

**Hangman Reimagined** is a full-stack vocabulary game built around the classic Hangman mechanic, redesigned as a progressive English-learning experience.

Instead of selecting words randomly, the game uses a structured vocabulary system that gradually increases difficulty as players progress through **100 levels of Classic Mode**.

The game combines traditional letter guessing with vocabulary intelligence, strategic lifelines, multiple game modes, player progression, hearts, statistics, and semantic learning features.

---

## Core Concept

The fundamental gameplay remains simple:

1. A hidden English word is selected.
2. The player sees the word's blank pattern.
3. The player guesses letters.
4. Correct letters are revealed.
5. Incorrect guesses cost hearts.
6. The player wins by revealing the complete word.
7. The player loses when all available hearts are exhausted.

The difference is what happens around that core mechanic.

Hangman Reimagined introduces a vocabulary engine that understands the characteristics and difficulty of each word and uses that information to create a structured progression.

---

# Game Modes

## Classic Mode

Classic Mode is the primary progression system.

It contains **100 levels**, with vocabulary difficulty increasing progressively.

### Difficulty Progression

| Levels | Difficulty |
|---|---|
| 1–4 | Very Easy |
| 5–9 | Easy |
| 10–19 | Easy / Intermediate |
| 20–29 | Intermediate |
| 30–39 | Challenging |
| 40–49 | Challenging+ |
| 50–59 | Hard |
| 60–69 | Hard+ |
| 70–79 | Advanced |
| 80–89 | Expert |
| 90–99 | Very Expert |
| 100 | Hardcore Expert |

Difficulty is not determined by word length alone.

The vocabulary engine considers:

- Word length
- Word frequency
- Spelling complexity
- Letter patterns
- Repeated letters
- Rare letters
- Semantic familiarity
- Category
- Part of speech
- Overall difficulty score

This prevents beginners from receiving extremely difficult words simply because they were randomly selected.

---

# Word Lifeline

The **Word Lifeline** is a strategic assistance mechanic.

It becomes available when the player reaches **Classic Level 5**.

When activated, the player chooses between two options.

## Reveal a Letter

Reveal one unrevealed letter from the current word.

The player receives additional information without automatically solving the word.

## Striking Clue

Receive a strong, one-sentence contextual clue about the word.

The clue should provide meaningful semantic information while avoiding directly revealing the answer.

### Example

Hidden word:

`ASTRONAUT`

Striking clue:

> This is the person who leaves Earth to work beyond its atmosphere.

The player still has to identify the word.

---

# Heart System

Classic gameplay uses a five-heart system.

### Rules

- Maximum hearts: **5**
- Incorrect guess: **-1 heart**
- Correct guess: no heart loss
- Hearts regenerate automatically
- One heart regenerates every **2 minutes**
- Complete regeneration takes **10 minutes**

Certain game modes and achievements can provide additional heart rewards.

Practice Mode does not consume hearts.

---

# Vocabulary Engine

The vocabulary engine is responsible for selecting appropriate words for each game mode and Classic level.

The system does not simply select:

```text
random word