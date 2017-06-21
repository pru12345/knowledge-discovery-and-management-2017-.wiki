# lab Assignment 2 

### 1.Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.

Spark Tasks:

## a.Map vs FlatMap

### Return a new distributed dataset formed by passing each element of the source through a function func, where flat map Similar to map, but each input item can be mapped to 0 or more output items (so func should return a Seq rather than a single item)

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/19449342_1192877750835422_93495205_o.jpg)

## b.Map Reduce and Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/19369281_1192885084168022_1590420201_o.jpg?raw=true)


### 2.In Class QuestionWrite a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).a.Write a function Fin Java using CoreNLP to extract Lemmatized Words b.Call the function F from a SparkTransformationfunctionc.Use 1 (c) diagram to guide the rest of the task.

### scala object

 ![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/2_scala.PNG)

### java class

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/2_java.PNG)

### results 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/2_result.PNG)


### 3.Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.

### scala object

 ![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/3_scala.png)

### feature extraction & Question processing 
 ![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/3_que.png)

 ![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/3_pos_que.PNG)

Questions : 

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/que_1.PNG)

![](https://github.com/pru12345/knowledge-discovery-and-management-2017-/blob/master/nlp%202/que_2.PNG)



