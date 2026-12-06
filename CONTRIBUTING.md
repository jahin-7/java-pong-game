# Contributing to Java Pong

Thanks for taking the time to help. Bug reports, fixes, docs and ideas are all welcome.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach before you spend time on it.
- Check the [open issues](https://github.com/jahin-7/java-pong-game/issues) so you don't duplicate work.
- Found a security problem? Don't open a public issue. Email jahinrashid7@gmail.com instead.

## Setting up

No dependencies, just a JDK (8 or newer).

```bash
git clone https://github.com/jahin-7/java-pong-game.git
cd java-pong-game
javac -d out *.java
java -cp out PongGame
```

Or open the folder in IntelliJ, Eclipse or NetBeans and run `PongGame`.

## Making a change

1. Fork the repo and create a branch from `main` (for example `fix/short-description`).
2. Keep each PR to one change. Small PRs get reviewed faster.
3. Write commit messages that say what changed and why, in plain words.
4. Update the README or docs if behaviour changes.

## Checks

There are no automated tests. Before opening a PR, compile with `javac` and play a round: both paddles move, the ball bounces off paddles and walls, and the score updates and resets correctly.

## Project rules

- Keep it dependency-free (plain AWT/Swing). It's meant to stay easy to read for people learning Java.
- Keep the classes small and readable over clever.

## Pull requests

Fill in the PR template, link the issue it closes (`Closes #12`), and add screenshots for anything visual. I'll review as soon as I can and may ask for changes. That's normal, not a rejection.

By contributing you agree that your work is released under this repository's licence, and that you'll follow the [Code of Conduct](CODE_OF_CONDUCT.md).
