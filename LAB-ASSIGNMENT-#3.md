# lab Assignment 3 

### 1.In Class QuestionGenerate theoutput (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

### Find out the top TF-IDF words for the above input
(John.,2.45),(started,2.35),(in,2.15(a,2.11),(fat,2.05),(saw,2.0),(rocky,1.99.0),(fish,1.87.0)(park.,1.85)(,1.8)
(caught,1.65),(little,1.55),(The,1.50),(the,1.40),(brook.,1.37),(bear,1.30),(chasing,1.28),(brook,1.25)
(John,1.20),(dog,1.88),(trout,1.75),(fine,1.70)

### Find out the top TF-IDF words for the lemmatized input.
(start,1.99),(in,1.98),(a,1.80),(fat,1.75),(see,1.70),(rocky,1.65),(fish,1.60),(park,1.55),(catch,1.50)
(little,1.46),(the,1.40),(bear,1.38),(brook,1.35),(John,1.30),(dog,1.29),(trout,1.25),(fine,1.20)
(chase,1.10),(.,1.0)

### Find out the top TF-IDF words for the n-gram based input.
(John.,2.35)(started,2.25)(in,2.15(a,2.10)(fat,2.05)(saw,2.0)(rocky,1.89.0)(fish,1.80)(park.,1.75)(,1.68)
(caught,1.55)(little,1.45)(The,1.40)(the,1.30)(brook.,1.27)(bear,1.20)(chasing,1.18)(brook,1.15)
(John,1.10),(dog,1.05)(trout,1.00)(fine,0.98)



### 2.In Class QuestionWrite a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Wordsa.

Try without NLP
Try with Lemmatizationc
Try with NGrams

code

lemma

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/lemma.png)

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/lemmaw2vec2.PNG)

ngram

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/nGram.png)
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/ngramout1.PNG)

if we try to run word to vect on the ngram-2 this throws an error showing that no synonymous are found. 

tfidf - word2vect

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/word2vec.png)


results:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/w2vec%20synonym.PNG)

### 3.Take home QuestionCreate a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questionsand answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.

code 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/question_ans.png)

questions
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/que1.PNG)

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%203/ques1.1.PNG)






