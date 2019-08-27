Github link : https://github.com/BhavanaDeepthi/Big_Data_Programming/tree/master/ICP2/Screenshots
### Use Case-1 : Finding the word count for the given input using MapReduce
* Input file is loaded from local file system to hdfs to perform Map Reduce tasks.
* Mapper takes the input data and breaks down into tuples (Key, Value pair). The input key value pair of Mapper is of type Object and Text and output key value pairs is of type Text and IntWritable. 
* Mapper task contains map method which takes three arguments : key, value and the context. Context object contains configuration data for the jobs. Here we are using StringTokenizer class which breaks down the input data into tokens.
* The output of Mapper task is given as input to Reducer task. Reducer task contains the reduce method in which we find the word count. The outputs of Mapper and Reducer are written to the Context object.
* Driver class contains the main class and it is responsible for execution of map and reduce classes.
### Source code
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP2/Screenshots/Use%20Case-1/Word%20count%20program-1.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP2/Screenshots/Use%20Case-1/Word%20count%20program-2.PNG)
### Output files visualization in hue
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP2/Screenshots/Use%20Case-1/Word%20count%20output%20in%20hue.PNG)
### output 
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP2/Screenshots/Use%20Case-1/Wordcount%20output.PNG)
### Use Case-2 : Counting the frequency of words in given text file that starts with letter ‘a’
* We are using the same logic which we used for Word Count, the additional logic added is refining the keys in Mapper class which starts with "a".
* Input file is loaded from local file system to hdfs to perform Map Reduce tasks.
* Mapper takes the input data and breaks down into tuples (Key, Value pair). The input key value pair of Mapper is of type Object and Text and output key value pairs is of type Text and IntWritable. 
* Mapper task contains map method which takes three arguments : key, value and the context. Context object contains configuration data for the jobs. Here we are using StringTokenizer class which breaks down the input data into tokens.
* The output of Mapper task is given as input to Reducer task. Reducer task contains the reduce method in which we find the word count. The outputs of Mapper and Reducer are written to the Context object.
* Driver class contains the main class and it is responsible for execution of map and reduce classes.
### Source Code
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP2/Screenshots/Use%20Case-2/Starting_a_1.PNG)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP2/Screenshots/Use%20Case-2/Starting_a_2.PNG)
### Output
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP2/Screenshots/Use%20Case-2/Output%20in%20hue.PNG)

