# lab assignment 

### 1.In Class QuestionWrite a simple spark program to read a dataset and do the following tasks
### a.Extract Triplets using OpenIE
### openie

Open information extraction (open IE) refers to the extraction of relation tuples, typically binary relations, from plain text. The central difference is that the schema for these relations does not need to be specified in advance; typically the relation name is just the text linking two arguments. For example, Barack Obama was born in Hawaii would create a triple (Barack Obama; was born in; Hawaii), corresponding to the open domain relation was-born-in(Barack-Obama, Hawaii). 

### openie-code

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/open_ie_call.PNG)

### openie-output

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/openie_output.PNG)

### b.Extract Semantic Meaning using ConceptNet

### ConceptNet:- 

ConceptNet is a freely-available semantic network, designed to help computers understand the meanings of words that people use.ConceptNet originated from the crowdsourcing project Open Mind Common Sense, which was launched in 1999 at the MIT Media Lab. It has since grown to include knowledge from other crowdsourced resources, expert-created resources, and games with a purpose.

### code:-

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/concept_net_que.PNG)

### output:-

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/conceptnet5.png)

### c.Extract Synonyms using WordNet
### code : 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/wordnet_code.PNG)
### output:
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/word_web.png)
d.Group the Data into LDA in below given pipeline and compare results

### i.Data=>LDA
### output 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/lda_tf.PNG)
### ii.Data=> NLP =>LDA
### output 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/lda_nlp_tf.PNG)
### iii.Data=>NLP=>StopWord=>LDA
### output 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/lda_nlp_stop_tf.PNG)
### iv.Data=>NLP=>StopWord=>TFIDF=>LDA
### output 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/lda_4.PNG)

we used different pipelines before doing lda comparing all the outputs, they produce different outputs for each instance because in the first case we use the pair of split words and term frequency and further process filter the junk words from raw words by nlp(lemmatization) and stopword removal, they remove the redundant words to make the classification done more accurately .  

### Question answering system : 

### concepnet Q&A
### code: 
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/QA%20conceptnet.PNG)
### output:
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/water.PNG)

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/water2.PNG)

### wordnet Q&A

### code:
![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/QA%20wordnet.PNG)
### output:

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%204/documentation/wordnet_ans.png)


