# Introduction to Image Classification

  - [1. Getting the data](#1-getting-the-data)
    - [Sources of data](#sources-of-data)
    - [What is a good dataset?](#what-is-a-good-dataset)
  - [2. Preprocessing the data](#2-preprocessing-the-data)
    - [Explore the data](#explore-the-data)
    - [Splitting](#splitting)
  - [3. Design the network architecture](#3-design-the-network-architecture)
  - [4. Train the network](#4-train-the-network)
  - [5. Evaluate the network](#5-evaluate-the-network)
  - [6. Challenges](#6-challenges)

Image classification is...

## 1. Getting the data

### Sources of data

There are several good sources of data for machine learning projects: https://gengo.ai/datasets/the-50-best-free-datasets-for-machine-learning/.

Or, it could also be possible to obtain them via Google Image Search.

For our project we got our dataset from Kaggle: [Challenges in Representation Learning: Facial Expression Recognition Challenge](https://www.kaggle.com/c/challenges-in-representation-learning-facial-expression-recognition-challenge).

### What is a good dataset?

An ideal dataset would exhibit all these qualities. In practice it may not be possible to find data with all these characteristics.

* Diverse
* Sufficiently large
* Unbiased
* Well labelled


## 2. Preprocessing the data

***

### Explore the data

Examine the data to understand its structure:

* Check for null values
* Check distribution of data across classes. We removed the "Disgust" class from our facial expression recognition dataset because we decided it was relatively insignificant (not enough examples compared to other groups)


### Splitting

The dataset 


## 3. Design the network architecture

## 4. Train the network

## 5. Evaluate the network

## 6. Our Challenges

### Picking a project

Our first idea was to build a Game AI with machine learning to play a racing game but we decided that it was too complex a problem as an "introduction to machine learning".

We then decided to pursue an image classification problem.

![Project Whiteboarding](./whiteboard.jpg)


### Overfitting

This is when the algorithm becomes very good at classifying the training data but performs poorly when attempting to apply it to new data, previously unseen. It is evident when validation accuracy plateaus but testing accuracy climbs. In our first attempt, validation accuracy remained at ~46

![Overfitting](./overfitting.png)


### Learning Machine Learning

### Learning Python

