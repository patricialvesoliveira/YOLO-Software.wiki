Most of the Machine learning utility functions code lies [here](https://github.com/patricialvesoliveira/YOLO-Software/blob/master/Core/MachineLearning/util.py)
## Utility Methods
### predict
This is the main method used to predict the output shape from given input data. It gets the training data (pre-trained or train it on the flay if pre-trained not present), featurize input data and predicts the value using KNN classifier.

### extract_features
This method extracts features from the input data. It calculates minimum bounded rectangle, triangle, area of given convex hull, perimeter and calculates features as explained in Algorithm section.



