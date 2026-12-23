<img src="docs/banner.svg" alt="Guess the Number. Find the number before your tries run out." width="100%">

A number guessing game for iPhone, and one of my first SwiftUI apps.

## How to play

1. Choose a level: **Easy** goes up to 50, **Medium** up to 100 and **Hard** up to 200.
2. Type a guess. The game tells you to go higher or lower, and how close you are.
3. You start with 1,000 points and 10 tries. Every guess costs 100 points.

Your best score is kept, even after you close the app.

## Run it

You need a Mac with Xcode and an iPhone or simulator on iOS 17.5 or later.

```sh
git clone https://github.com/Harshit-3055/GuessTheNumber.git
cd GuessTheNumber
open "Guess The Number.xcodeproj"
```

## What I learned

- Keeping a game's state with `@State`, and a high score with `@AppStorage`
- Building a screen from `Form`, `Picker` and `TextField`
- Managing the keyboard with `@FocusState`
- Showing results with alerts

## Ideas for later

Animations, sound effects and a leaderboard.
