### Questions:
- How is AI making decisions about the weapons system?
- Is the ICS module being monitored by AI? If so, how?
- How does the weapons system work?
- How does the ICS network work?
	- SCADA system simulation



IDS System - Security compromise. You can create one that looks at all the inputs and gives an output. 
- You can also implement multiple micro-IDS (checks if individual components are working properly, for example, looking at the weapons system and) - it is easier to to implement smaller IDS
- Or you can have one big IDS - that is big and takes a lot more time
- "if it is working fine, do nothing, if it is not working, do something"
- With the navigator, the native navigator works in one way, AI works in another
	- The AI model 


AI is a black box where you give some input and get some output
Spencer did the physics (he is still here at JHU)
- take input from CSV, do some pre-processing (get ridd of outliers, etcc..), and then select values you need for your decision making (with the weapon system, the AI model detects anomolies in the features of the weapons system). Then, the machine learning model has a training period, then you can actually test the data set. You compare if the predictions match what you expect. Then you throw it in the black box and it makes a decision and 
	- Random forrest or decision tree models (decision tree regressor for navigations)
	- Classification and regressor are the two types for supervised learning (supervised is lighter than unsupervised, and more explainable) We need to define which machine learning model to use... 
	- Do not train the model on the entire data set (there were 500,000 data points for the battleship, they didn't need to train it on all of that)
		- Instead, take a sample to save time. Say, 100,000. This significantly reduces training and testing time. Model complexity increases exponentially, so the time to run increases exponentially. 
		- Chinmay spent multiple days running each model. If you are using online platforms, there is a time cut off. 
		- There are functions in python that can help you take samples from a dataset rather than the whole set. WE NEED TO DO THIS.
		- Machine learning papers are all about benchmarking. For example, you compare results from random forrest and decision tree, and talk about the accuracy in the paper.  (Comparing methods, and how you selected this one).

- Start on the AI now. Use dummy AI datasets. 
	- Think about what elements you need to feed the AI navigator. 
	- Ask chatGPT for a dummy data set for 1000 rows for example and train it based on that.
	- OR you can look for data sets online.

Chinmay Shows the Code:
- We need to figure out what features we need to extract. 


- 

