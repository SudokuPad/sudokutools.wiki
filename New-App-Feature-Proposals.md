## Puzzle Prototyping Feature
### Goal:
To enable a setter to include some amount of javascript with a puzzle to implement a new feature for testing

### Issues:
* How to prevent from malicious code executing from within the SudokuPad website
* How to avoid or mitigate errors or deprecations
* How to keep included code compact

### Potential approaches:
* Make this "opt-in" for the solver.
	> This would push responsibility on them. Perhaps show source code to them.
* Make this a manual process.
	> Puzzles can be submitted and moderators will determine if safe. Puzzle would be published on server. Testing by setter still an issue
* Make this a special client on different domain.
	> Allows separation of "safe" and "unsafe" puzzle environments. Makes setting and testing easier. Still dangerous for solver.
* Create a tight API or even custom language subset.
	> Could solve many issues, but much more complex to implement. Might still have "hidden/unknown" dangers.
