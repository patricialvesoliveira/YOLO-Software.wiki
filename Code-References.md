Most of the Machine learning utility functions code lies [here](https://github.com/patricialvesoliveira/YOLO-Software/blob/master/Core/MachineLearning/util.py)
## Utility Methods
### getTrainingData
CACHED_LOCATION is file location where we store pre-featurized training data. If it's not present, we convert raw coordinates at TRAINING_LOCATION to feature vector on the fly.

### predict
This is the main method used to predict the output shape from given input data. It gets the training data (pre-trained or train it on the flay if pre-trained not present), featurize input data and predicts the value using KNN classifier.

### extract_features
This method extracts features from the input data. It calculates minimum bounded rectangle, triangle, area and perimeter of given convex hull and calculates features as explained in Algorithm section.

### findknn
FinKnn is the classifier method which uses K-nearest neighbour to determine the closes match of coordinates from training data.




