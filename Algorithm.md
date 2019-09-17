YOLO uses Machine Learning to determine the shape of the movement of the robot. We get coordinates from the mouse sensor and find the bounding shapes. We used the concept of Convex Hull to determine the best-fit shapes from relative coordinates. The current model can determine the following shapes: rectangle, triangle, circle. We then convert these to determine feature space as follows:
1. Squared Perimeter of figure / Area of figure
2. Area of minimum bounding triangle / Area of figure
3. Area of minimum bounding rectangle / Area of figure
4. Area of minimum bounding circle / Area of figure
5. The perimeter of figure / Perimeter of a minimum bounding rectangle
6. Squared area of figure / (Area of minimum bounding triangle) * (Area of minimum bounding rectangle)

We run these features through a KNN algorithm to find the shape from a given input. KNN classifier classifies the input into one of the following outputs: Circle, Rectangles, Loops, Spikes, Curls, and Straight Line.

![UMLOverview](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/MLWorkFlow.png)
The prediction accuracy for this model with n=3 is 94%.
