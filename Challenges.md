# Our Challenges

## Picking a project

Our first idea was to build a Game AI with machine learning to play a racing game but we decided that it was too complex a problem as an "introduction to machine learning".

We then decided to pursue an image classification problem.

![Project Whiteboarding](./whiteboard.jpg)


## Overfitting

This is when the algorithm becomes very good at classifying the training data but performs poorly when attempting to apply it to new data, previously unseen. It is evident when validation accuracy plateaus but testing accuracy climbs.

Here is the testing output:

![Overfitting](./overfitting.png)

And here is the graph:

![Overfitting](./overfitting-graph.png)

## Solving Overfitting

There are three main approaches for mitigating overfitting:
1. Data Augmentation: Manipulating the data (images) in various ways to create new examples, thus increasing diversity and quantity of data
2. Batch Normalization: 
3. Dropout: Randomly deactivating nodes to reduce co-dependency between nodes, improving performance of individual nodes and making the model more robust.

We have used all three to improve performance and reduce overfitting.

## Learning Machine Learning with Python

This learning project has exposed us to new ideas and concepts. Between us we had some existing awareness of Python so the primary challenge has been concepts in machine learning, and using Python ML tools and libraries such as scikit-learn, numpy, pandas, tensorflow, matplotlib, and seaborn.

**scikit-learn**: we used this to split our data into training and testing datasets.

**numpy**: optimized for matrix(array) manipulation. In the data, an image is represented as a large array of integers.

**pandas**: for data manipulation and analysis, we use it to process our dataset which was in the form of a `csv` file, reading it into *dataframes*

**tensorflow**: in which we build our Convolutional Neural Network. The high level Keras API is used to interact with TensorFlow. 

**matplotlib**: Used to plot the graphs of the training output

**seaborn**: Used for the graphs illustrating class distribution