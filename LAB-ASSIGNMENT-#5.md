LAB ASSIGNMENT #5

## Task 1

### Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.

## Conduct  and compare K-Means vs LDA 
k-means 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/kmeans.JPG)

lda 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/lda.JPG)

### Kmeans Vs LDA

If you aware of Gaussian Mixture Model you can check the difference between K-means and GMM. The difference is K-means is hard clustering and GMM is soft clustering as LDA. In most cases with LDA and GMM you will have better results than with K-means in topic detection, just because GMM and LDA better model the problem where single document may belong to several different topics.

## Conduct and compare Different Feature Vectors

1)FV1: Data => NLP => TF==> Feature Vector 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/tfnlp.JPG)

2)FV2: Data => NLP => TFIDF => Feature Vector

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/tfnlp.JPG)

3)FV3: Data => TFIDF  => Feature Vector

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/tfidf.JPG)

### Random Forest:

1)FV1:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/rftf.JPG)

2)FV2:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/rf.JPG)

3)FV3:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/rftfidf.JPG)

### Naïve Bayes 

1)FV1:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/nbtf.JPG)

2)FV2:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/nb.JPG)

3)FV3:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/nbnonlp.JPG)

### Decision Tree

1)FV1:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/dttf.JPG)

2)FV2:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/dt.JPG)

3)FV3:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp5/dtnonlp.JPG)


Accuracy Comparsion

Naive bayes  - 45.33 
radom forests - 53
Desition trees - 47 


task 2 

Assuming each line in data set as an independent topic and try to group them into clusters and this question is fed into model this gives the most relevant sentences from the document. 

code : 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/code.PNG)
results : 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/que_ans.PNG)