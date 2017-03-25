#Math Problem Solving

### Description
<p>Edwin's Mathem Problem Solving code gives Edwin the capability to read a math problem, solve it, and write the answer in the proper position. This project aims to make Edwin more organic by slowing down his problem solving and showing more of the steps, so to speak. Additionally, the angle of "Edwin does your homework" is appealing for demos.</p>

### Tools Used:
- [Ubuntu 14.04](https://www.ubuntu.com/)
- [Python](https://www.python.org/)
- [OpenCV Vision Library](http://opencv.org/)
- [Atom Text Editor](https://atom.io/)
- [ROS Indigo](http://www.ros.org/)
- Endoscope USB Camera

### Technical Explanation

#### Part 1: Reading Equation <br />
Edwin reads text by using the OpenCV library to perform image processing and select the individual letters as contours. In the event that a symbol has more than one line (=, i, %), each line is saved as an individual contour. This means that Edwin is reasonably good at recognizing single-contour symbols (a, 4, +), but currently cannot recognize multi-contour symbols. 

##### 1.1: Support Vector Machine <br />
Once the individual contours are selected, they are fed into an SVM, which is a Support Vector Machine, created using OpenCV. An SVM is one method of classification of many different items which takes training data and calculates a hyperplane that divides different samples. Then, for a new piece of data, the SVM determines which grouping the data falls in and classifies the data accordingly.
 For more specific information on SVMS, read the OpenCV documentation article [Introduction to Support Vector Machines](http://docs.opencv.org/2.4/doc/tutorials/ml/introduction_to_svm/introduction_to_svm.html).
##### 1.2: Ambiguous Contour Resolution
When defining symbols through individual contours, certain symbols are impossible to find and-or distinguish. For example, an equality sign (=) is characterized as two separate horizontal lines. Individually, this means that all equals signs are labeled as two subtraction signs (-). To fix this problem, the program sorts out "ambiguous contours" as it defines them - any horizontal or vertical lines, as well as dots, are separated out into a separate list of tuples, with a tuple being defined as the contour, the contour's x-position, and the contour's y-position. Because ambiguous symbols are entirely built out of ambiguous contours, looping through the ambiguous contour list and comparing their positions can allow construction of ambiguous symbols. As en example, suppose that a dot is selected. A dot can be part of 5 different ambiguous symbols: a lowercase i (i), an exclamation point (!), a colon (:), a semicolon (;), or a division sign. Each of these symbols is different in some way, so an if-tree will be able to distinguish between them. If another dot has an x-position nearly identical to the chosen dot, and a y-position that is close to the dot, the character is probably a colon. Similar position comparisons can be run on 

#### Part 3: Solving 
##### 3.1 Parsing for Sense
Edge cases:
o and 0
l and 1
##### 3.2 Determining the Problem
##### 3.3 Solving Algebra
###### 3.3.1 Building the Tree
###### 3.3.2 Solving the Tree

### Links
* Math Programming article: [K Nearest Neighbors and Handwritten Data Classification] (https://jeremykun.com/2012/08/26/k-nearest-neighbors-and-handwritten-digit-classification/)
* [MNIST Data Set](http://yann.lecun.com/exdb/mnist/)


*This Github page is currently under construction. Last edited on 2/25/17 by [C.Novak](https://github.com/ConnorNovak)*
