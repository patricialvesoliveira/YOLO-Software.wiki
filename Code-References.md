Most of the Machine learning utility functions code lies [here](https://github.com/patricialvesoliveira/YOLO-Software/blob/master/Core/MachineLearning/util.py).
## Utility Methods
### getTrainingData
CACHED_LOCATION is a file location where we store pre-featurized training data. If it's not present, we convert raw coordinates at TRAINING_LOCATION to feature vector on the fly.

### predict
This is the main method used to predict the output shape from the given input data. It gets the training data (pre-trained or train it on the flay if pre-trained not present), featurize input data and predicts the value using the KNN classifier.

### extract_features
This method extracts features from the input data. It calculates the minimum bounded rectangle, triangle, area, and perimeter of given convex hull and calculates features as explained in the [Algorithm section](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Algorithm).

### findknn
FinKnn is the classifier method which uses K-nearest neighbor to determine the closes match of coordinates from training data.




