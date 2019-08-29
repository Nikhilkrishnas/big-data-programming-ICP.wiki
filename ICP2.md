## Name – Nikhil Shravan Krishna Sanka

## Class ID – 25

## Objective :

-The main objective of this programming is to
1. To count the frequency of words in the given input with the Map-Reduce Algorithm.
2. To count the frequency of words given in a text file that starts with letter ‘a’.

## Configurations :

1. Create a new file and add the JAR files using the following steps.
*create new java project &gt; Add external libraries &gt; usr &gt; lib &gt; Hadoop (All Hadoop libraries)
*Add external libraries &gt; usr &gt; lib &gt; Hadoop &gt; client &gt; (All Hadoop libraries) &gt; finish.

2. Export the project as JAR file using following steps
*Rightclick on ProjectName &gt; Export &gt; java &gt; jar file&gt; browse &gt; finish.

## Feature Steps :

## Case 1:

To count the number of words, we have a WordCount class. The Map-Reduce Algorithm has two
functions- Mapper function and Reducer function. In the Mapper function, the words in the input are
taken and key pairs are formed. The Key pairs are given to the reducer function. In the Reducer function,
the words are shuffled, Word Count is done. The output is the frequency of the words repeated in the
input.

## Input given :

A text file has been provided as the input by the instructor.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/12i.JPG))

## Output :

- In the output all the words are represented in the form of key-value pairs. Each word and the total number of times that 
  word has been repeated will be shown in the output.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/output1%20icp2%20bdp.JPG)

## Case 2:

-This is similar to Case -1, but here the frequency of words starting with letter ‘a’ is counted. We have
 Mapper and Reducer functions. In the Mapper functions, all the words are checked whether the letter
 ‘a’ is present as the starting letter. If the letter ‘a’ is found, all those words form a Key-Value pair. In the Reducer 
 function, the words are shuffled, Word Count is done and output is displayed.

## Inputs given :

- The same input text file that we use for the first task will be used here.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/12i.JPG)

## Output :

- The letters starting with 'a' or 'A' will be displayed in the output along with the count of total number of times those 
  words have been repeated.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/2o.JPG)


## Case 3:(BONUS)

-In this case we create an input file with a set of numbers as numbers.txt file. We use the wordcount program to filter 
 out the prime numbers and display it once. We used the prime number algorithm and given the input file. The output 
 produced displays the prime numbers from the input file each repeated once.

## CODE :

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/pl.JPG)

## Input:

- A text file with a set of numbers will be given as input.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/pi.JPG)

## Execution :
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/pe.JPG)

## Output :

- The prime numbers have been displayed once each in the output. 
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/icp%202%20bdp/po.png)