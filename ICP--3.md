### Name : Bhavana Deepthi Kota
### Class ID : 20

Objective:-
To create a Map-Reduce program for matrix multiplication

## Tools:-
cloudera,virtualbox,java,hadoop



we have two phase classes that are the mapper and reduce classes and one main class for the matrix multiplication. Suppose we have two matrices as m and n and in the mapper phase, for each element in both matrices are divided into the key and value pairs so the tuples for m matrix is in the form of (i,j,mij) and n matrix tuples are (j,k,njk). In this phase the key and value pairs are formed in the form of (i,k)(m,j,mij). After this it goes to the reducer phase where the pre-processing is done which meant the inner product of the first element in the first row and first element in the first column of the second matrix and this goes on and we get A*B matrix and each element in the result matrix is the unit of computation.

### Code Screenshots
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20JAVA/code1.PNG?raw=true)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20JAVA/code2.PNG?raw=true)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20JAVA/code3.PNG?raw=true)

### Output Screenshots:-
## INPUT MATRIX:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20JAVA/matrixoutput.PNG?raw=true)
## MATRIX VIEW:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20JAVA/outputindownloads.PNG?raw=true)
## ### OUTPUT MATRIX:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20JAVA/output1.PNG?raw=true)

### HUE VISUALIZATION:-

## HUEINPUT VIEW:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_08_14.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_08_32.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_08_43.png)

## CLOUDERA:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_10_49.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_11_25.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_12_14.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_13_06.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_13_22.png)

## HUE-OUTPUT VIEW:-
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_36_28.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_36_40.png)
![](https://github.com/BhavanaDeepthi/Big_Data_Programming/blob/master/ICP3/SCREENSHOTS%20IN%20HUE/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_09_09_2019_20_37_11.png)