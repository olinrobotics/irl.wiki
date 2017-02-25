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
#####1.1: Support Vector Machine <br />
Once the individual contours are selected, they are fed into an SVM, which is a Support Vector Machine, created using OpenCV. An SVM is one method of classification of many different items which takes training data and calculates a hyperplane that divides different samples. Then, for a new piece of data, the SVM determines which grouping the data falls in and classifies the data accordingly.
 For more specific information on SVMS, read the OpenCV documentation article [Introduction to Support Vector Machines](http://docs.opencv.org/2.4/doc/tutorials/ml/introduction_to_svm/introduction_to_svm.html).

*This Github page is currently under construction. Last edited on 2/24/17 by [C.Novak](https://github.com/ConnorNovak)*