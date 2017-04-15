### Description 
Gesture characterization is a script that enables Edwin to interact with a user by identifying the user's movement and classifying it. The characterization is determined using the k-nearest neighbours machine learning algorithm, which can classify motions into gesture groups. In order to implement this, we create bag files of certain gestures, which became the training data for the k-NN machine learning algorithm. 

One of the applications of this gesture characterization is for a game of Simon Says where Edwin is Simon. Using this script, Edwin can determine whether the user is correctly executing the command of Simon when they have a command with "Simon says". 

#### Tool Used:
 Ubuntu 14.04
 Python

#### Step One:
Created a script that determines whether two points are within a close range of each other.