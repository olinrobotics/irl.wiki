# Math Problem Solving

### Description
<p>Edwin's Mathem Problem Solving code gives Edwin the capability to read a math problem, solve it, and write the answer in the proper position. This project aims to make Edwin more organic by slowing down his problem solving and showing more of the steps, so to speak. Additionally, the angle of "Edwin does your homework" is appealing for demos.</p>

### Tools Used:
- [Ubuntu 14.04](https://www.ubuntu.com/)
- [Python](https://www.python.org/)
- [OpenCV Vision Library](http://opencv.org/)
- [Atom Text Editor](https://atom.io/)
- [ROS Indigo](http://www.ros.org/)
- PyCharm 2017.1
- Endoscope USB Camera

### Technical Explanation

#### Part 1: Reading Equation <br />
Edwin reads text by using the OpenCV library to perform image processing and select the individual letters as contours. In the event that a symbol has more than one line (=, i, %), each line is saved as an individual contour.

##### 1.1: Image Pre-Processing <br />
To find symbols in the image, 
##### 1.2: Support Vector Machine <br />
Once the individual contours are selected, they are fed into an SVM, which is a Support Vector Machine, created using OpenCV. An SVM is one method of classification of many different items which takes training data and calculates a hyperplane that divides different samples. Then, for a new piece of data, the SVM determines which grouping the data falls in and classifies the data accordingly.
 For more specific information on SVMS, read the OpenCV documentation article [Introduction to Support Vector Machines](http://docs.opencv.org/2.4/doc/tutorials/ml/introduction_to_svm/introduction_to_svm.html).
##### 1.2: Ambiguous Contour Resolution
When defining symbols through individual contours, certain symbols are impossible to find and-or distinguish. For example, an equality sign (=) is characterized as two separate horizontal lines. Individually, this means that all equals signs are labeled as two subtraction signs (-). To fix this problem, the program sorts out "ambiguous contours" as it defines them - any horizontal or vertical lines, as well as dots, are separated out into a separate list of tuples, with a tuple being defined as the contour, the contour's x-position, and the contour's y-position. Because ambiguous symbols are entirely built out of ambiguous contours, looping through the ambiguous contour list and comparing their positions can allow construction of ambiguous symbols. As en example, suppose that a dot is selected. A dot can be part of 5 different ambiguous symbols: a lowercase i (i), an exclamation point (!), a colon (:), a semicolon (;), or a division sign. Each of these symbols is different in some way, so an if-tree will be able to distinguish between them. If another dot has an x-position nearly identical to the chosen dot, and a y-position that is close to the dot, the character is probably a colon. Similar position comparisons can be run on 

#### Part 2: Solving 

After a string of digits is received from Part 1, there is a calculator part of the program that parses and solves whatever expression is given to it. 

##### 2.1 Parsing for Sense
Edge cases:
o and 0
l and 1
^ vs **?
##### 2.2 Determining the Problem
##### 2.3 Solving Algebra

Whereas a function for evaluating mathematical expressions is built into Python, a function for solving an algebraic expression is not. Python can not inherently solve 'x+1=2', let alone something more complicated like '(x+2)/3=1'. How Edwin will approach this problem is to break the equation into a tree based on the order of operations, and then solve it segment by segment until only the variable is left. For a simple expression like x+1, the tree would look like this:  
![alt-text](https://github.com/olinrobotics/edwin/blob/master/images/x-1tree.png "tree for x+1")

For a more complicated expression, such as 3x+1, the nodes must follow the order of operations:

![](https://github.com/olinrobotics/edwin/blob/master/images/3x-1tree.png "tree for 3x+1")
  
Unless parentheses are involved, such as in (x+2)/3:

![](https://github.com/olinrobotics/edwin/blob/master/images/-x-2-div3tree.png "tree for (x+2)/3")

###### 2.3.1 Building the Tree

At the most basic level, building the tree is a simple idea. Find the next operator in the reverse order of operations, and create a node at that operator. 

As a first step, it would check if there are any minuses or pluses. If there are, it finds the rightmost one and divides the equation into two parts at the operator. The tree is stored as a tuple with three parts: (operator, left side, right side). For example, the equation 3x+1 would become (+, 3x, 1). This process is recursive; it repeats itself for the second and third element of this tuple until there are no more operators. 

If there are more no pluses or minuses, it checks for multiplication and division. If there were any minuses or pluses in the previous iteration, this element would be inside a tuple, creating a tuple inside of a tuple. For this example, the tree would become like so: (+, (*, 3, x), 1). After it has found all of those, it moves on to exponents. The process repeats until there are no more operators in the second or third elements of any tuple. 

###### 2.3.2 Special Case: Parentheses 
###### 2.3.3 Solving the Tree

### Links
* Math Programming article: [K Nearest Neighbors and Handwritten Data Classification] (https://jeremykun.com/2012/08/26/k-nearest-neighbors-and-handwritten-digit-classification/)
* [MNIST Data Set](http://yann.lecun.com/exdb/mnist/)


*This Github page is currently under construction. Last edited on 4/7/17 by [H.Kolano](https://github.com/hkolano)
