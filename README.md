# Wordle Solver

An automated Wordle solver built in Python, using entropy (information theory) to pick the smartest possible guess at every step — plus a human-playable version of the game itself.

## Why I built this

I got kind of obsessed with Wordle over the past few weeks — playing it daily, trying to figure out if there was an actual "optimal" strategy or if I was just getting lucky. That curiosity turned into: why not code the optimal strategy myself and see how it actually performs? This project is the result.

## How it works

The solver doesn't guess randomly — it plays like a strategist narrowing down suspects. At every step it:

1. Makes a guess and gets feedback (🟩 correct spot, 🟨 wrong spot, ⬛ not in the word)
2. Throws out every remaining candidate word that couldn't produce that exact feedback
3. From what's left, picks the next guess that's mathematically most likely to narrow things down further
4. Repeats until it's solved (or runs out of attempts)

### Core components

- **`find_answer(guess, answer)`** — the scoring judge. Compares a guess against the answer letter by letter and returns a green/yellow/black feedback pattern, correctly handling duplicate letters using `Counter` so a repeated letter doesn't get over-credited.

- **`best_guess(possible_answers)`** — the strategist. For every candidate word still in play, it simulates how that guess would split the remaining word list across all possible feedback patterns, then computes the **Shannon entropy** of that split. The guess with the highest entropy — i.e. the one that narrows the field the most evenly no matter what feedback comes back — gets picked.

- **`play_game(...)`** — ties it together recursively: guess → get feedback → filter candidates → pick next best guess → repeat, until all green or 6 attempts are used. The very first guess (`CRANE`) is hardcoded rather than entropy-computed, since running the entropy calculation over the *entire* word list before any filtering has happened is expensive — this is a common real-world Wordle-solver shortcut.

- **`play_wordle()`** — a simple human-playable version of the game, reusing the same `find_answer` scoring logic.

## Example run

```
Attempt 1: guessed CRANE -> ⬛ ⬛ 🟩 ⬛ 🟩 
Attempt 2: guessed STALE -> 🟩 🟨 🟩 🟨 🟩 
Attempt 3: guessed SLATE -> 🟩 🟩 🟩 🟩 🟩 

Solved in 3 attempts
```

## Tech stack

- Python (`collections.Counter`, `math`, `random`)


## What's next

This version runs entirely in a notebook/terminal. As I pick up more frontend skills, I want to turn this into an actual interactive web app — a real Wordle board you can play against the solver on, watch it "think" (see the entropy scores live as it narrows down candidates), and visually compare different opening-word strategies. Right now it's a proof of concept for the algorithm; the plan is to make it something people can actually click around in.
