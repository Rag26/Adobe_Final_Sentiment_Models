## Introduction
This project aims to develop a sentiment analysis model to help Adobe’s Creative Content team assess audience engagement in two ways: sentiment analysis and whether the comment is product-related. We trained existing Hugging Face models on comment data from YouTube to better their accuracy on this use case. 

## 👥 The Team and Roles

| Name            | Role            | Major                                     |
| --------------- | --------------- | ----------------------------------------- |
| Tanay Joshi   | Project Manager | Data Science & Economics                   |
| Kelley Liang     | Project Manager | Electrical Engineering & Computer Science    |
| Raghav Aggarwal | Senior Analyst  | Computer Science                          |
| Radhika Goyal     | Senior Analyst  | Electrical Engineering & Computer Science                              |
| Nishanth Kairamkonda         | Senior Analyst         | Electrical Engineering & Computer Science                              |

### Running the Application in Google Colab
You don’t need to install anything or clone the repository locally. Just follow these steps:

### Links to both Google Colabs
Sentiment Classifier: https://colab.research.google.com/drive/1bx40OKJkb11XVHZFqv7TyZSWRvoMoivM?usp=sharing

Product  Related Classifier: https://colab.research.google.com/drive/1qppfPIwc0WBl1O2coeND2w-0fZtYHGz2?authuser=1#scrollTo=IjyolOn0kU6k

 ### Prerequisites
  - A Google account
  - Internet access
  - No local setup required — everything runs in the browser via Google Colab


### How to Run
- Click on the Colab link provided
- Once the Colab notebook opens, click:
 ```bash
Runtime → Run all
```
- Wait for the code to execute. You may be prompted to grant Colab permissions the first time.

## Tech Stack

- **Python**: A versatile programming language used for data processing and analysis.
- **Pandas**: A powerful data manipulation library used for cleaning, transforming, and analyzing structured data.
- **Pytorch**: A framework used to build, train, and test machine learning and deep learning models.
- **Hugging Face**: An open-source platform providing access to state-of-the-art machine learning models, particularly for natural language processing (NLP).


## The Process

**Labelling the Data**  
The first step of being able to train a model for a task like classification is to label the data. This basically means, for all the existing data we collected, we manually label each comment as either positive, negative, or neutral. Furthermore, initially, we also gave each comment an engagement label from these categories: engagement, feature, appreciation, bugs, questions, criticism, and other. However, we soon changed it to: product (features or bugs + questions about the product), criticism, engagement, appreciation, and other. In the end, we just kept two classes: product-related or not.

 
  
**Training & Testing**  
We needed to train (make a model good at classifying) two models. One model that would classify whether a comment is positive, negative, or neutral, and one model that would classify whether a comment is product-related or not. Out of all the data we had, 1208 comments, 80% of it was used to train the model. 20% of the data was then used to test the model. This is important because just because a model is good during training, it doesn’t mean it will perform well when it sees new examples. We tried a variety of models to see which performed the best: Deberta v3 base, electra-base-discriminator, xlm-roberta, RoBERTa, distilRoBERTa, and Bert-base-uncased. We ended up with the best accuracy of 83%.

**Refining our Classes**  
A big part of this whole process was refining the label classes for the comments. We started off with 7 classes (engagement, feature, appreciation, bugs, questions, criticism, and other); however, our accuracy wasn’t crossing 60% and this makes sense. With such limited data, it’s difficult to make any size model learn how to accurately classify comments into 7 different categories. So then we changed into 5 classes; however, our model was still not crossing 70%. Finally, we labeled the data as just product-related or not, and were able to get an accuracy of 83%.





## Challenges

The two biggest challenges were the lack of data and the size of these HuggingFace models. The biggest bottleneck in training accurate models is the quantity and quality of the data. With only a limited number of comments from YouTube videos, it was very difficult to get a really high accuracy, because there aren’t enough examples for the model to learn from. Furthermore, comments in general tend to be low-quality data, because people say so many random things – a lot of outliers. Secondly, some of these HuggingFace models are really big, and often, while trying to train them, our laptops would hang or crash. However, the smaller models weren't getting as good an accuracy. 

## Next Steps

If we were to go about making sure we could get an accuracy of 95%+ for both tasks, we would need much more data. Thousands of examples that would need to all be manually labeled. Also, with access to better hardware, we could run more iterations of training these models, changing their parameters each time, in an attempt to increase the accuracy.



                  


