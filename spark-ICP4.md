Name : Nikhil Shravan Krishna Sanka

Class ID : 23

## AIM :

1. Spark Streaming using Log File Generator.
2. To write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
3. Spark Streaming for Character Frequency using TCP Socket.(Bonus)

## PROCEDURE : 

## PART-1 : 

* Spark streaming using Log File Generator.

* In the file.py program, we give the lorem.txt text file as the input and this program produces output by generating the log files from the lorem.txt file.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/file.PNG)

* This is the lorem.txt input file.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/loremtxtinput.PNG)

* Initially we run the file.py program and then consecutively run the streaming.py program after that.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/streaming.PNG)

# Output : 

* After we execute the streaming.py file and then execute the file.py which generates the log files and saves them in the log folder.

* Output log files which are being generated after executing the file.py.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/filelogoutput.PNG)

* The log files output are stored in the log folder.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/logfiles.PNG)

* Output generated bt the streaming.py program.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/streaming.output1.PNG)

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/streaming.output2.PNG)

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/streaming.output3.PNG)

## Part-2 

* Spark Streaming for TCP Socket.

* The word count program which does the word count through map reduce model to the input we give in the cmd.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/wordcountprog.PNG)

* Initially, we start the port 6000 using the netcat command in cmd and then execute the wordcount.py program.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/wordcountcmdinput.PNG)

## OUTPUT : 

* Lines typed as input in the terminal which is running the netcat server will be counted and printed as output every second.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/wordcountoutput.PNG)

## BONUS : 

* Spark Streaming for Character Frequency using TCP Socket:

* In this part of the ICP, we count the individual character number.

# INPUT : 

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/characterfreqprog.PNG)

* Initially, we start the port 6000 using the netcat command in cmd and then execute the characterfreq.py program.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/characterfreqcmdinput.PNG)

## OUTPUT : 

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-4/bdpsparkicp4/characterfreqoutput.PNG)

