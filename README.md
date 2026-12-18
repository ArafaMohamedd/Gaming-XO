# XO Gaming

A Tic-Tac-Toe game built with Flutter, for two people sharing one phone or for one person against the computer. The board fills in a single tap, the game follows every row, column and diagonal as it goes, and it stops the moment someone wins. It is a small app, and the whole game is a few hundred lines of Dart.

## What it does

- A 3x3 board where X and O take turns, with the active player shown above it
- Play against the computer, which takes a win when it sees one and blocks the other side's line
- A switch for two players on the same device
- Win detection across all eight lines, with the result announced and the board locked
- A reset to clear the board and start again
- A layout that follows the phone's orientation

## Built with

- Flutter and Dart, no third-party packages
- Plain `StatefulWidget` and `setState` for turn, result and board state
- `lib/game_logic.dart` for the move handling, the win check and the computer's move, `lib/home_screen.dart` for the board UI and `lib/main.dart` for the app

## My role

A practice project I built while learning Flutter. I wrote the game logic, including the computer's move selection, and the board UI.

## Inside the app

The board on an empty start, a game against the computer, and a finished game with the winning line.

|  |  |  |
|:--:|:--:|:--:|
| <img src="screenshots/01-empty-board.jpg" width="200" alt="Empty board"><br>**Empty board** | <img src="screenshots/02-vs-computer-hard.jpg" width="200" alt="Playing the computer"><br>**Playing the computer** | <img src="screenshots/03-x-wins.jpg" width="200" alt="X wins"><br>**X wins** |

## Running it

```bash
flutter pub get
flutter run
```
