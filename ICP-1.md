# Visualization of Hadoop file with Hue

## Data sets used 
Dataset 1 : https://umkc.box.com/s/ums4eav9ms5ejlyo7m5qnruhq917zafr     
Dataset 2 : https://umkc.app.box.com/s/gwha5sfufjat6o1cg2wcbturni9fsvmr

Step-1 : Two datasets shakespeare and word_list are downloaded from the above links. These data sets are uploaded into hdfs using the following commands.


Creating the directory--`hdfs dfs -mkdir /hadoopfiles/`   
Copying the  shakespearefile from local desktop to hdfs -- `hdfs dfs -copyFromlocal /Desktop/ICP1/shakespeare.txt /hadoopfiles/`   
Copying the  word_list from local desktop to hdfs -- `hdfs dfs -copyFromlocal /Desktop/ICP1/word_list.txt /hadoopfiles/`

Appending the word_list file to shakespeare file and storing the result in outputfile --`hdfs dfs -cat /hadoopfiles/shakespeare.txt /hadoopfiles/word_list.txt|hdfs dfs -put -/hadoopfiles/output.txt`   

