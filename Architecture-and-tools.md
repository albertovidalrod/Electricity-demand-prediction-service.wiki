# Architecture

## Introduction

The goal of this project is to build an automated MLOps pipeline to:
- Fetch data from two APIs, transform it and store in a feature store
- Re-train a machine learning model (algorithm is yet to be determined) to predict electricity demand given a set of inputs
- Serve the train model as a prediction service
- Monitor the performance of the model and the data and trigger the re-training of the model if required

These ideas are captured by the following diagram.
![MLOps_pipeline](https://cloud.google.com/static/architecture/images/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning-3-ml-automation-ct.svg)

*Automated MLOps pipeline. Source: [Google MLOps](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)*

## Feature store
A feature store is a centralised repository for storing, managing, and serving machine learning features or attributes used for training predictive models. The developers of Feast, an open-sourced feature store, wrote a [great article](https://feast.dev/blog/what-is-a-feature-store/) that explains feature stores in depth.

# Tools

## Data Management
* [Git LFS](https://git-lfs.com). Git LFS is the tool currently used for data management since it's very easy to integrate with GitHub and GitHub Actions.
* [Data Version Control](https://dvc.org). 

## Feature store
The choice of feature store hasn't been made yet.
* [Feast]