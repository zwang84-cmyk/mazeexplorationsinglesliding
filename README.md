# Sliding Puzzle Maze Game

An interactive game that combines Huarong Dao-style sliding puzzles with maze navigation.

## Game Flow

### 1. Preview Phase (3 seconds)
- The complete, solved maze is displayed
- Study the layout carefully - this is your reference for solving the puzzle
- A countdown shows the remaining time

### 2. Puzzle Phase
- The maze tiles are scrambled using valid sliding moves
- Click on tiles adjacent to the empty space to slide them
- Goal: Restore the correct maze layout
- Once solved, automatically transitions to maze navigation

### 3. Maze Navigation Phase
- A purple dot appears at the START position
- Move your mouse to guide the dot through the maze
- The dot follows your mouse but stays constrained to the white paths
- Goal: Navigate from START to the door

### 4. Victory
- Reach the door to win
- Click to play again

## Game Mechanics

### Sliding Puzzle Rules
- 4x4 grid with 15 tiles and 1 empty space
- Tiles can only slide into the adjacent empty space (Huarong Dao rules)
- Each tile contains a piece of the maze pattern

### Maze Navigation
- Purple dot follows mouse movement
- Cannot leave white paths
- Smooth movement constrained to valid paths
- Door marks the goal position

## Visual Elements

- **Black background**: Main canvas color
- **White paths**: Maze corridors
- **Purple dot**: Player character
- **Brown door with gold knob**: Goal/exit
- **Green "START" label**: Starting position
- **Dashed outline**: Empty tile space (puzzle phase)

## Technologies

- Pure HTML5 Canvas
- Vanilla JavaScript
- No external dependencies

## How to Play

1. Open `index.html` in a web browser
2. Study the maze during the 3-second preview
3. Solve the sliding puzzle to restore the maze
4. Navigate the purple dot from START to the door
5. Win and play again!

## Design Philosophy

Minimalistic design focusing on core gameplay mechanics:
- No extra features beyond the core requirements
- Clean black and white aesthetic
- Simple, intuitive controls
- Progressive challenge (solve → navigate)
