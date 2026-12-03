# monty-hall-problem

A Python 3 Monte Carlo simulation of the **Monty Hall Problem**. The program repeatedly plays the three-door game and measures the contestant's winning rate under different strategies.

In particular, it lets you compare what happens when the contestant:

- keeps their original door,
- switches to the remaining door, or
- chooses randomly between the two remaining doors.

It also supports two ways for Monty to select which goat to reveal: choosing the first available goat or choosing randomly.

## Related article

For a walkthrough of the problem, the probability theory, and experiments using Python, see my article:

**[Using Python to Explore the Monty Hall Problem](https://www.linkedin.com/pulse/using-python-explore-monty-hall-problem-michael-becker/)**

## What is interesting about the Python implementation

The program uses several approachable Python features:

- **Monte Carlo simulation** — instead of relying only on formulas, it runs the game thousands of times and reports the observed win percentage.
- **`argparse`** — command-line options make it easy to vary each strategy without changing the source code.
- **Random number generation** — the standard-library `random` module selects the car's location, the contestant's first pick, Monty's goat, and random second picks.
- **Strategy functions** — the simulation is organized around small, interchangeable functions such as `monty_pick_random()` and `contestant_pick_again_swap()`.
- **Dynamic dispatch through function references** — the selected strategy is assigned to `run_game`, `montys_pick_algorithm`, or `contestants_second_pick_algorithm`, keeping the main simulation loop strategy-independent.
- **Explicit game state** — a three-element list represents the stage using `0` for a goat, `1` for the car, and `-1` for the door Monty has opened.

## Requirements

- Python 3
- No third-party packages

## Usage

Run the default simulation with 10,000 games:

```bash
python3 monty.py
```

The defaults are:

- Monty chooses a random available goat.
- The contestant switches to the other unopened door.

### Examples

Simulate the original game without a switch decision:

```bash
python3 monty.py --simple-game
```

Have Monty reveal the first available goat:

```bash
python3 monty.py --monty-pick-first
```

Keep the original door:

```bash
python3 monty.py --contestant-picks-same
```

Switch after Monty reveals a goat:

```bash
python3 monty.py --contestant-picks-swap
```

Choose randomly between the remaining doors:

```bash
python3 monty.py --contestant-picks-random
```

Run a larger simulation:

```bash
python3 monty.py --number-runs 1000000
```

### Command-line options

```text
usage: monty.py [-h] [--simple-game] [--monty-pick-random]
                [--monty-pick-first] [--contestant-picks-same]
                [--contestant-picks-swap] [--contestant-picks-random]
                [--number-runs NUMBER_RUNS]

options:
  -h, --help            show this help message and exit
  --simple-game         Run a simple game, with no swapping.
  --monty-pick-random   [Default] Monty picks a random goat if possible.
  --monty-pick-first    Monty picks the first goat possible.
  --contestant-picks-same
                        The contestant keeps the first door they picked.
  --contestant-picks-swap
                        [Default] The contestant swaps the door they picked
                        with the other one.
  --contestant-picks-random
                        The contestant randomly selects between the two
                        doors left.
  --number-runs NUMBER_RUNS
                        How many times to simulate the game. Default = 10,000
```

## Expected results

With a large enough number of runs, the results should approach the theoretical probabilities:

- **Keep the original door:** approximately 1/3 chance of winning.
- **Switch after Monty reveals a goat:** approximately 2/3 chance of winning.
- **Choose randomly between the remaining doors:** approximately 1/2 chance of winning.
- **Simple game without Monty revealing a goat:** approximately 1/3 chance of winning.

Because the simulation uses random sampling, short runs will vary.

## License

MIT License. Copyright © 2016 Michael Becker.
