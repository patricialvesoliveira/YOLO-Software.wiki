YOLO uses Machine Learning to determine the shape of movement of the robot. We get coordinates from mouse sensors and find the bounding shapes. We use the concept of Convex Hull to determine the best fit shapes from relative coordinates. Current model can determine following shapes: rectangle, triangle, circle. We then convert these these to determine feature space as follows:
1. Squared Perimeter of figure / Area of figure
2. Area of minimum bounding triangle / Area of figure
3. Area of minimum bounding rectangle / Area of figure
4. Area of minimum bounding circle / Area of figure
5. Perimeter of figure / Perimeter of minimum bounding rectangle
6. Squared area of figure / (Area of minimum bounding triangle) * (Area of minimum bounding rectangle)

We run these features through KNN algorithm to find the shape from given input. KNN classifier classifies the input into one of the following output: Circle, Rectangles, Loops, Spikes, straight line.
![UMLOverview](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/UMLOverview.png)
![](https://www.dropbox.com/s/t7efszx9kb1ugcc/Screenshot%202019-05-24%2017.21.55.png?dl=0)
The prediction accuracy for this model with n=3 is 94%
