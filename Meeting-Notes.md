### 10/2/204 Meeting with Andrew

Attendance: Zeyin, Liz, Andrew

- Simulator and AI model - as the ship encounters obstacles, ai system would kick in
- Ship has a number of waypoints is trying to get to
- Battleship simulator:
	- Uses arcade
	- Anything in green is what the ship sees, and what it makes decisions based on
	- Had set scenarios
	- Battleshipview.py. builds the gui and creates calls the simulator
	- ![[Pasted image 20241002090615.png]]
	- Entity config sets up a generic ship: Geometry, speed, attached systems
	- Scenario Config: sets up ship, waypoints, weapons targets (didnt actually use),  battleship ID
	- WORLD SECTION:
		- Gaurdrails define the size of window, obstacles
	- Battleship module should be modular 
	- Every function basically has an update function for the modules to interact with eachother
	- Navigation fuction does a lot 
	- Radar sonar is the circle around the ship detecting collisions
	- The current simulator cant change speed
	- Navigation does not take into account obstacles, the supervisor handles that
		- Base navigator is on board, base remote navigator sends a post request elsewhere (good for collaboration)
	- PointAvoidanceNavigator (use this one)
	- The battleship logs everything it does
		- Every component has a logging package
	- The AI model is being fed the CSV results
	- As the user, you can take control (spacebar pauses the sumulation, you can use your left and right keys to change the navigation) The idea behind using the L and R keys is to be able to train the AI model
	- Green line is minimum safe area, the brown is radar - this is the only thing the battleship knows about
	- Blue linee is battleship current heading, but the black line is the heading pointed to the next waypoint
	- Reference 11 and 12 in the paper is the code containing the physics

Questions from Zeyin:
- in Battleship model: 193, this is what is feeding the physics engine. call getNextPosition, this interacts with the vehicle simulator (spencer worked on the physics)


Andrew Recommendations: 
- The simulator runs slow because the update function is tied to the arcade event loop (the gui is what slows it down) Recommend decoupling the simulation from the event loop (run the simulation first, then show it in the gui)
- Rewrite this in PyQt6 instead of arcade (the inputs are not as good) PyQT6 can handle this a lot faster and the rendering is faster
- See what happens when there's 2 subs? Andrew designed it this  way but it wasn't implemented
- Andrew used chatGPT to generate ship geometry coordinates - make it like a dummy shape
- Split the project up into groups: get the simulator working fast, use PyQT6




Is the geometry used only for the collision and the visualization?
How did you generate the map? - Geometry is being created using the shapely package (use this)

Should our sub just go from left hand to right hand side of screen?