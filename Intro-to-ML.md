# An Introduction to Machine Learning

*Note from Dave: Document is a work-in-progress. I'm using this for my ML learning notes but when it's done it can be our "Introduction to Machine Learning" learning document*

I am working my way through [Machine Learning Recipes with Josh Gordon](https://www.youtube.com/playlist?list=PLOU2XLYxmsIIuiBfYad6rFYQU_jL2ryal) playlist. This document is a summary. I am using Google Colaboratory Python 3 notebook to work through examples.

## A definition

ML is the study of algorithms that learn from examples and experience instead of relying on  hard-coded rules.

## Our problem
We want to be able to look at photos of faces and be able to determine the emotion being expressed. This is a *classification* problem, which comes under supervised learning.

From the scikit-learn tutorial, [Machine learning: the problem setting](https://scikit-learn.org/stable/tutorial/basic/tutorial.html#machine-learning-the-problem-setting):

>**classification:** *samples belong to two or more classes and we want to learn from already labeled data how to predict the class of unlabeled data... Another way to think of classification is as a discrete (as opposed to continuous) form of supervised learning where one has a limited number of categories and for each of the n samples provided, one is to try to label them with the correct category or class.*

i.e. our *samples* are our collection of images of facial expressions, each of which we want to label with the correct emotion (the *category or class*).

## Training the *Classifier*

A classifier is like a box of rules, and we use a learning algorithm to figure out the rules for us. The technique to write the classifier automatically is called *supervised learning*. To code this, we use scikit-learn. We use a learning algorithm to train to the classifier.

> ```
> Supervised Learning Recipe:
> 
> +----------+
> |          |      +------------+      +-------------+
> | Collect  |      | Train      |      | Make        |
> | Training |  ==> | Classifier |  ==> | Predictions |
> | Data     |      |            |      |             |
> |          |      +------------+      +-------------+
> +----------+
> ```

1. *Collect Training Data:* Examples of the problem we want to solve, tabulated. Each row of the table represents a single example. Each column describes a feature of that particular example. **Features** are characteristics that differentiate between examples. The last column will be the **Label**.
2. *Train Classifier:* We use the examples to train the classifier to correctly associate feature(s) with a label. The larger the dataset and the more varied the data, the better the classifier will be.
3. *Make predictions*: the resulting classifier is a Machine Learning model that can be used to make predictions.

There are many types of classifiers. While a decision tree is the most straightforward to visualise, we are ultimately looking to use a Convolutional Neural Network because they better suited to image classification

\<*End of [Machine Learning Recipes #1: Hello World](https://youtu.be/cKxRvEZd3Mw)*>

## Pipeline for Supervised Learning

* Partition data into a Training set, and Testing set
* Classifier is like a function, f(x)=y that can be used to determine the label *y* for given features *x*
* The body of that function is what we want to *learn*
* Machine Learning is about using training data to adjust/learn the parameters of the model/function
* The accuracy of the resulting model can be validated by having it classify the Testing set data, that it would not have encountered before

