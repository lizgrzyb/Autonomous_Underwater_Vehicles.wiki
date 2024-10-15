*Updated 10/15/2024
The purpose of this document is to outline outstanding work, help develop a roadmap to complete this project, and help us find any gaps in our work this far.*

**Group members - please review and add any tasks that are not captured here.**
### Research/Planning:
- [ ] Develop threat model for next gen attack sub (previous team used STRIDE threat model)
- [ ] Based on the defined attacks, how should the sub simulator respond? i.e. should it stop moving?
- [ ] Compile research on the next gen attack sub. Some questions that should be answered:
	- [ ] What is the size and shape of the sub?
	- [ ] What are the key capabilities and features?
	- [ ] Where geographically will it likely opperate?
	- [ ] How does it behave physically? Speed? Max depth? Typical operating depth? Range?
	- [ ] What is the intended purpose of the sub? What are its targets?
- [ ] Develop simulator framework diagram. This should describe how our model works and inform how we build it out. (The previous group has this in their paper).
- [ ] Determine how the ICS network and weapons networks will be implemented (use battleship paper as reference)
- [ ] Synthesize the physics from the research stage, determine how it can be implemented in our code.
- [ ] Evaluate which AI models should be tested to oversee the navigator, weapons system, and ICS system. (We will use Python Scikit, which has a variety of AI tools and models)
- [ ] How will we evaluate our project? What will our results look like?
- [ ] Write abstract for the project, **due 10/31**
- [ ] Finalize project plan, **due 10/31**

### Implementation:
- [ ] ICS System module:
	- [ ] Develop the ICS system module. It should capture key features and functions of the sub
	- [ ] Implement attacks that can be simulated on the ICS system module.
	- [ ] Provide a method for data from the ICS to be evaluated by the AI monitor, and a way for the AI monitor to send control information to the ICS
	- [ ] Implement a way to analyze the performance of the AI monitor for the ICS system
- [ ] Weapons System Module:
	- [ ] Develop the weapons system. Using information from the research stage, modify the battleship weapons system specific to the next gen attack sub.
	- [ ] Implement attacks that can be simulated on the weapons system
	- [ ] Implement the Security monitor for the weapons system
- [ ] Navigation Module:
	- [ ] Integrate proper physics into python code
	- [ ] Adapt the current GUI window to fit a reasonable operating window, based on questions answered in research and planning stage.
	- [ ] Develop environment scenarios to test the model (this should include physical obstacles, the submarine itself, and any initial conditions in the YAML files)
	
### Evaluation:
- [ ] Determine how the simulator and AI models should be evaluated and quantified in the paper (this is vague, we need to figure out how we are evaluating our project).
- [ ] Run iterations of the testing to collect results data (also vague, need to figure out specifics)

### Paper/Presentation:
- [ ] Develop figures for the paper/presentation
- [ ] Develop tables and/or graphs for paper/presentation
- [ ] Develop research paper draft (below is a rough outline for planning purposes):
	- [ ] Finalize the abstract
	- [ ] Literature Review
	- [ ] Methods (describing in detail how our code works):
		- [ ] Overview of how the entire package works
		- [ ] Submarine opperation (describes how the navigator module works)
		- [ ] ICS Network (how the ICS module works)
		- [ ] Weapons System (how the weapons system works)
	- [ ] Threat Model
		- [ ] Likely attacks/threats to the submarine
		- [ ] Our selected attacks/threats mapped to a threat model
	- [ ] AI monitor for Navigation module
		- [ ] How it works
		- [ ] How we trained it
	- [ ] AI monitor for security (ICS and/or Weapons system)
		- [ ] How it works 
		- [ ] How we trained it
	- [ ] Evaluation (how we evaluated our model):
		- [ ] Setup
		- [ ] Procedure
	- [ ] Results
	- [ ] Limitations (what could have been improved?)
	- [ ] Future Work
- [ ] Presentation (outline to be developed)



### Critical Questions (Preventing us from moving forward in some capacity):

(add questions for Dr. Watkins here)

### General Questions (That will need to be answered, but not as urgently):

(add general questions here)

