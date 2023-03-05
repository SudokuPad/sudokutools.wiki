[Live stream about this page](https://www.youtube.com/watch?v=Ky25kGYZPN4)

## How to propose a new feature?
* Detailed description of how a concrete implementation might work
* Why feature is enjoyable and setters would want to use it
* Sample puzzles (3-5), either via theater of mind or layed out via descriptions and diagrams
* How can this feature be taught to new players
* How can this be expanded and generalized to combine with other features and puzzle types
* What are potential conflicts and issues

## Feature Proposals
[Sven's SudokuPad New Feature Ideas (Google Sheets)](https://docs.google.com/spreadsheets/d/1F1FMpOWHOW7hRScUj6SK85Ux9WChIboTaXxNu2m3GhU/edit)

## How to test feature concepts?
1. Description and annotated screenshots
2. Theatre of mind, imagine rules, etc
3. Simple functional prototype (javascript on codepen, etc)
4. Implementation via extension or user script
5. Rough alpha implementation on SudokuPad
6. Beta implementation on SudokuPad

## Properties of High Quality Features
1. Interactions should be reversible and have minimal negative consequences
2. Interactions should not be time-dependent
3. Cause and effect should be easily deducible and understandable
4. Effect should be predictable and testable by setter

## High-Level Concepts
### Multiple Phases
* Solve one kind of puzzle to reveal another
* E.g. shading -> sudoku

### Simple puzzle, animated reward
* Perhaps even interactive reward
* Marble Run, etc

### Multiple puzzles connected by external factors
* Puzzle packs, CYOA

### Puzzle as environment
* Moving critters or characters
* Labyrinths or game maps for tower defense, marble run, etc

### Animated Characters
* Player character controlled in some fashion interacting with board
* Critters interacting with board and acting in some predictable fashion

### Dynamic Cell
* Cells can change or affect other parts of puzzle
* Cell could be forming part of a machine or mechanism
* Cell could change and react to other things in puzzle

## Rough Feature Ideas
* Fog Of War! (done!)

* Marble Run (prototype)
	* Imagine a gravity driven marble falling in from some source and rolling along a path
	* Path depends on placed elements, such as lines or shading
	* Marble may be triggered once, continuously, or just after solve
	* How is marble affected?
	* What does the marble do?

* Breakable Block
	* Hidden cell (or cage)
	* Basically a local version of fog
	* What triggers the reveal?
	* Just hide cells, or alternate versions of cells?

* Bomberman
	* Some mechanic that triggers something like an explosion affecting cardinal neighbors
	* What's the trigger? Placed digit, perhaps
	* What's affected? Perhaps hidden cells are uncovered
	* How does it work in detail? Range? Timing? Critters?

* Minesweeper
	* Additional interactions? Place flags?
	* Additional feedback, automatic coloring for mines, etc?
	* New symbols/visuals?

* Pick and Place (Drag and drop)
	* Make partial sub-grids available for the player to drag into a specific location
	* This can be used for battleship mechanics
	* Solve several 3x3 mini-puzzles and assemble into a 9x9
	* Place one or more arrangements of clues into various locations on the board

* Morphing Cells
	* Cells have different values or clues at different times according to some progression
	* Solving parts of the puzzle reveals additional clues that changes the digits
	* Puzzle passes through several stages where the same cell has different values over time

* Critters and Mobs
	* Creatures (or numbers) that actively move about the board to some effect
	* Perhaps placing digits will direct the creatures in new directions
	* Could be breaking blocks to reveal new clues
	* Could change existing clues such as rotating arrows or lines

* Player Character
	* A player character that's controlled directly or indirectly
	* Move towards selection, or turn on certain digits, etc
	* Could reveal clues, place digits, etc.
	* Perhaps needs to be guided to certain cell
	* guide through labyrinth, created by numbers or player or setter

* Labyrinth (caves, paths, etc)
	* Paths or walls defined explicitly or via digits to control critters or character
	* This includes things like loop puzzles (train on a track), caves, etc

* Factorio Mechanic
	* Digits or other elements represent devices to manipulate or move characters or digits
	* Imagine rotating features to create paths, or combine digits to create others
	* For example, digits are fed in on conveyor belts that need to be combined and placed
	* Imagine an arrow sum literally sums it's arrow cells and creates a new digit to place

* Mirrors
	* Mirror lines that can reveal or generate new clues or digits
	* Perhaps mirrors can be placed or moved

* Dynamic Puzzle
	* The solution is not a full board state, but something else (e.g. digits in specific location)
	* Place tools and elements to manipulate digits and board state to achieve solution
	* Cells may change multiple times, as well as clues may move or be moved

* Sliding Puzzle
	* Either digits, fog or clues are moved around to reveal or shift clues or digits
	* Or clues are moved in recognisable patterns, and player needs to wait for
	* specific configuration to place digits.
	* Slide whole rows, columns or boxes

* Moving Clues
	* A smaller set of clues move in certain patterns
	* Digits can only be place when they match the clues
	* Some cells may have multiple value values, but only one globally correct one

* Multi-dimensional Puzzle
	* Multi-layer, sides of a cube, or connected rooms
	* Puzzle may rotate or shift up/down or horizontally and vertically
	* Clues might interact or be shown as semi-transparent overlays, etc

* Puzzle Packs
	* Linear sequence of puzzles connected with simple story or text
	* May have some optional puzzles, e.g. simpler example to learn constraint

* Choose-Your-Own-Adventure (CYOA)
	* Multiple puzzles linked by short story bits
	* Generally branching in nature
	* Multiple plays required to see all puzzles and endings
	* Choices may affect difficulty or types of constraints, etc

* RPG
	* Player properties or inventory
	* Either within a puzzle or across a puzzle pack, certain actions give certain items or stats
	* Items or stats affect future gameplay
	* How do player stats or items affect gameplay?
	* Can this be done with fixed, pre-designed puzzles?
	* Perhaps the player can only see certain types of clues, etc?

* Rogue-like
	* A set of puzzles (see puzzle pack or CYOA) that solve differently according to collected stats or items in prior games
	* How do we evolve gameplay?
	* How do we design puzzles that solve differently according to external factors?
	* (See Egyptian pack)

* Multiplayer Coop (prototype)
	* Two or more plays collectively solve the same puzzle

* Multiplayer Versus
	* See versus mode in Tetris
	* Sync or async mode
	* Simple time challenge?
	* In async mode, actions of player one affect solve of next player of same puzzle
	* In sync mode, certain actions affect other puzzle to make it harder while both players solve
	* How do you design a puzzle where seeing a second player solve does not invalidate your own?
	* Handle critters so specific digits don't matter?

* Multi-board Puzzle
	* Separate "game" and "control" puzzle boards
	* Player(s) use control board to affect game board
	* Game board is what needs to be solved
	* Interaction might be via character or critter or other mechanic
	* Control board may be a simple as a joypad, or could be a small puzzle of its own
	* Could be used for multiplayer battleships

* Sokoban
	* Push digits or elements with a character or critters or other mechanic
	* Reveal or place or move clues or digits
	* Could be a separate phase, before or after solving digit puzzle

* Tower Defense
	* Digits are defensive elements that affect critters
	* Critters move along paths towards target
	* Potentially insert wrong digits temporarily to serve dynamic gameplay

* Bomb defusing

* Escape room

* Switch light, different set of clues in shadow or light

* Rubik's Cube

* Tile Matching

* Connect Four

* Lights Out

* Pac-man

* Frogger

* Interactive Elements
	* Press button or spin wheel

* Tetris Mechanics

* Chess Mechanics

* 3D Labyrinth
	* Solved or partially solved puzzle may be traversed in first-person as labyrinth
	* Why? To what end?
