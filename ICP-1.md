# Visualization of Hadoop file with Hue

## Data sets used 
Dataset 1 : https://umkc.box.com/s/ums4eav9ms5ejlyo7m5qnruhq917zafr     
Dataset 2 : https://umkc.app.box.com/s/gwha5sfufjat6o1cg2wcbturni9fsvmr

Step-1 : Two datasets shakespeare and word_list are downloaded from the above links. These data sets are uploaded into hdfs using the following commands.


Creating the directory--`hdfs dfs -mkdir /hadoopfiles/`   
Copying the  shakespearefile from local desktop to hdfs -- `hdfs dfs -copyFromlocal /Desktop/ICP1/shakespeare.txt /hadoopfiles/`   
Copying the  word_list from local desktop to hdfs -- `hdfs dfs -copyFromlocal /Desktop/ICP1/word_list.txt /hadoopfiles/`

Appending the word_list file to shakespeare file and storing the result in outputfile --`hdfs dfs -cat /hadoopfiles/shakespeare.txt /hadoopfiles/word_list.txt|hdfs dfs -put -/hadoopfiles/output.txt`   

![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP1/SCREENSHOT/image%20(1).png)

Step-2 : Visualizing the files with hue
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/raw/master/ICP1/SCREENSHOT/PHOTO-2019-08-23-12-48-48.jpg)  

Step-3 : Visualizing the first 10 lines of merged data set ---`hdfs dfs -cat /hadoopfiles/output.txt| head -10`   

Visualizing the last 10 lines of the merged data set---`hdfs dfs -cat /hadoopfiles/output.txt| tail -10`   

Step-4 : Creating a new textfile "Icpii.txt" and loading it into hdfs --- `hdfs dfs copyFromlocal Desktop/Icpii.txt /hadoopfiles/`   

Step-5 : Appending all the three files in hdfs  and store them in a newfile "output1.txt" ---` hdfs dfs  -cat /hadoopfiles/*/|hdfs dfs -put - /hadoopfiles/output1.txt` 

![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP1/SCREENSHOT/image.png) 


