# Snake AI (Java)

This is a computer player for a snake game. Four snakes share a board where the edges wrap around, so going off one side brings you back on the other. Each turn the program has 50 milliseconds to choose one move: up, down, left or right. Snakes grow by eating apples and die if they hit a body. In a head-on crash, the longer snake wins.

I built this snake to compete in a student league. My result: Division 1, rank 20.

## How it plays

Every turn it works out a score for each of the four moves and picks the best one. It looks at these things:

- Finding the apple: it works out the real walking distance to the apple, going around other snakes, instead of just heading straight at it.
- Staying out of traps: it counts how much free space it would have after a move, so it doesn't swim into a pocket it can't escape from.
- Planning ahead: it imagines its next several moves and picks the safest path. It thinks one move deeper at a time until the time runs out, so all four options are always judged fairly.
- Using its own tail: a snake's tail keeps moving out of the way, so it counts those cells as free when planning. It also makes sure it can always get back to its own tail, so it never seals itself in.
- Avoiding crashes: it stays away from squares that a longer snake could move into at the same time.
- Claiming space: it tries to control more of the board than its opponents, which squeezes them out.
- Hunting: when another snake is clearly shorter, it tries to corner it.
- Choosing its fights: it gives up on an apple an opponent will reach first. The longer it gets, the fewer risks it takes for apples, because dying loses all of its length.

## Running it

Compile it with `javac -d build Snake.java`. Then test it against the built-in opponents with `python launch.py gauntlet "cmd:java -cp build Snake"`. The game itself was provided by the course, so it isn't in this repository.

## Tuning

The settings at the top of `Snake.java` control how cautious or greedy the snake is. I changed one setting at a time, played several games, and compared apples eaten, deaths and kills. Setting `DEBUG = true` makes it record how far ahead it is looking and what happened each time it died.
