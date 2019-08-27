Github link : 
### Use Case-1 : Finding the word count for the given input using MapReduce
* Input file is loaded from local file system to hdfs to perform Map Reduce tasks.
* Mapper takes the input data and breaks down into tuples (Key, Value pair). The input key value pair of Mapper is of type Object and Text and output key value pairs is of type Text and IntWritable. 
* Mapper task contains map method which takes three arguments : key, value and the context. Context object contains configuration data for the jobs. Here we are using StringTokenizer class which breaks down the input data into tokens.
* The output of Mapper task is given as input to Reducer task. Reducer task contains the reduce method in which we find the word count. The outputs of Mapper and Reducer are written to the Context object.

