# Connect Four Game - Blazor

A classic Connect Four game built with ASP.NET Core Blazor as part of the CSE 325 Week 4 Assignment.

## Overview

This project is an interactive implementation of the Connect Four game using Blazor's component-based architecture and server-side rendering.

## Features

### Core Game Features
- **7x6 Game Board**: Classic Connect Four grid with 7 columns and 6 rows
- **Two-Player Gameplay**: Players alternate turns dropping colored pieces
- **Win Detection**: Automatically detects horizontal, vertical, and diagonal wins
- **Draw Detection**: Recognizes when the board is full with no winner
- **Visual Feedback**: Animated piece drops and player indicators
- **New Game**: Reset button to start a fresh game

### Additional Feature: Game Statistics Tracker ⭐

As required by the assignment, I've implemented a **Game Statistics Tracker** that:

1. **Tracks Player Wins**: Keeps count of how many games each player has won
2. **Total Games Counter**: Displays the total number of games played in the current session
3. **Persistent Session Stats**: Statistics remain visible throughout multiple games
4. **Visual Display**: Shows stats in a clean, organized panel below the game board

#### Why This Feature?
This feature enhances the gaming experience by:
- Adding competitive tracking for players
- Encouraging multiple game sessions
- Providing historical context for the current gaming session
- Making the game more engaging for repeated play

## Technology Stack

- **ASP.NET Core Blazor** (.NET 8.0)
- **Blazor Server** rendering mode for real-time interactivity
- **C#** for game logic
- **CSS** for styling and animations

## Project Structure

```
ConnectFour/
├── Components/
│   ├── Pages/
│   │   ├── Home.razor          # Welcome page with game rules
│   │   └── Board.razor         # Main game board component
│   └── App.razor               # Root application component
├── wwwroot/
│   └── css/
│       └── board.css           # Game styling and animations
└── Program.cs                   # Application entry point
```

## How to Run

1. Ensure you have .NET 8.0 SDK installed
2. Navigate to the project directory:
   ```bash
   cd ConnectFour
   ```
3. Run the application:
   ```bash
   dotnet run
   ```
4. Open your browser and navigate to the URL shown in the terminal (typically `http://localhost:5294`)

## Game Rules

1. Players take turns dropping colored discs into a 7-column, 6-row grid
2. The pieces fall straight down, occupying the lowest available space
3. The first player to form a horizontal, vertical, or diagonal line of four wins!
4. If the board fills up with no winner, the game is a draw

## Implementation Details

### Game Logic
- **Board State**: Represented as a 2D byte array (`byte[6,7]`)
- **Win Detection**: Checks all four directions (horizontal, vertical, and both diagonals)
- **Player Management**: Simple toggle between Player 1 and Player 2

### Styling Features
- Smooth drop animations using CSS keyframes
- Hover effects on buttons
- Color-coded player pieces (Red and Orange)
- Responsive design for different screen sizes
- Pulsing winner message animation

## Assignment Requirements Met

✅ Complete the "Build Connect Four game with Blazor" Microsoft Learn module  
✅ Implement core game functionality  
✅ Add one additional feature (Game Statistics Tracker)  
✅ Professional UI with animations and styling  
✅ Ready for video demonstration

## Future Enhancement Ideas

- Move history display showing each move made
- Consecutive win streak tracker
- Customizable piece colors
- AI opponent
- Undo/Redo functionality
- Save/Load game state
- Sound effects and music

## Author

Created for BYU-Idaho CSE 325 - .NET Software Development  
Week 4 Assignment

## License

Educational project - BYU-Idaho CSE 325 Course

---

**Note**: This project demonstrates understanding of Blazor components, event handling, state management, and component-based UI development.
