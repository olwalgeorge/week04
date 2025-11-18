# Video Demonstration Guide

## What to Show in Your Video

### 1. Introduction (15-20 seconds)
- "Hi, I'm [Your Name] and this is my Connect Four game built with Blazor for CSE 325 Week 4"
- Show the home page briefly
- Click "Play Game" button

### 2. Core Game Demonstration (30-40 seconds)
- **Show the game board**: Point out the 7x6 grid
- **Play a few moves**: Click on different columns to drop pieces
- **Highlight visual features**:
  - "Notice the animated piece drops"
  - "The current player indicator shows whose turn it is"
  - "Player 1 is red and Player 2 is orange"
- **Demonstrate a win**: Play until one player gets 4 in a row
  - Show the winner message appearing

### 3. Additional Feature Explanation (40-60 seconds)
This is the most important part!

**Script suggestion:**
> "For my additional feature, I implemented a **Game Statistics Tracker**. As you can see here at the bottom of the game board, the tracker displays:
> 
> - The number of wins for Player 1
> - The number of wins for Player 2  
> - The total number of games played in the current session
>
> Let me demonstrate how it works..."

**Then show:**
1. **Point to the stats panel** before playing
2. **Play a complete game** until someone wins
3. **Point out** how the win counter incremented for the winning player
4. **Point out** how the total games counter increased
5. **Click "New Game"** button
6. **Play another quick game** (you can click fast to fill columns quickly)
7. **Show the stats updating again** after the second game ends

**Explain the value:**
> "This feature enhances the gaming experience by:
> - Allowing players to track their performance across multiple games
> - Adding a competitive element where friends can challenge each other
> - Encouraging continued play to improve win records
> - Making the game more engaging for repeated sessions"

### 4. Code Demonstration (Optional - 30-40 seconds)
If time permits, briefly show:
- Open `Board.razor` in VS Code
- Point to the stats variables (lines ~50-53):
  ```csharp
  private int Player1Wins = 0;
  private int Player2Wins = 0;
  private int TotalGames = 0;
  ```
- Point to where stats are updated in the `PlayPiece` method (around line 70-80)
- Show the HTML section that displays the stats (around line 35-41)

### 5. Conclusion (10-15 seconds)
- "The game is fully functional with win detection in all directions"
- "The statistics tracker successfully adds value to the user experience"
- "Thank you for watching!"

## Technical Points to Mention

1. **Blazor Server**: "Built using Blazor Server for real-time interactivity"
2. **Component-based**: "Uses Blazor's component architecture"
3. **State Management**: "Game state is managed in the component with proper updates"
4. **Win Detection**: "Implements win detection in four directions: horizontal, vertical, and both diagonals"

## Quick Demo Path (If Short on Time)

1. Show home page → Click Play Game (5 sec)
2. Play 2-3 moves quickly (10 sec)
3. Show current player indicator (5 sec)
4. Complete a game showing winner (15 sec)
5. **Point out stats panel and explain feature** (30 sec)
6. Reset and show another quick game (20 sec)
7. Show stats updated again (10 sec)
8. Conclusion (5 sec)

**Total: ~2 minutes**

## Testing Checklist Before Recording

✅ Application runs without errors  
✅ Home page loads correctly  
✅ Game board displays properly  
✅ Pieces drop correctly in all columns  
✅ Win detection works (test horizontal, vertical, diagonal)  
✅ Draw detection works  
✅ Stats panel visible and positioned correctly  
✅ Stats increment correctly after each game  
✅ New Game button resets the board (but keeps stats)  
✅ Visual animations work smoothly  

## Recording Tips

- Use screen recording software (OBS, Camtasia, or built-in Windows Game Bar)
- Speak clearly and at a moderate pace
- Use your mouse cursor to point at features as you explain them
- Keep the video between 2-4 minutes
- Test your audio before recording the final version
- Practice once before recording

## Common Issues to Avoid

❌ Don't forget to explain WHY you chose this feature  
❌ Don't just play the game without narration  
❌ Don't spend too long on basic features (focus on YOUR addition)  
❌ Don't forget to show the stats updating multiple times  
❌ Don't rush through the statistics feature explanation  

## File Upload Checklist

After recording:
1. ✅ Save video in a common format (MP4, MOV)
2. ✅ Upload to YouTube, Google Drive, or Canvas
3. ✅ Test the video link in an incognito browser
4. ✅ Ensure video is publicly accessible or shared correctly
5. ✅ Submit the link in Canvas

---

Good luck with your video! The statistics tracker is a solid additional feature that adds real value to the game. Make sure to emphasize this in your demonstration! 🎮🎥
