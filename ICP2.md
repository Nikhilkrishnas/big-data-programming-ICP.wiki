Name – Nikhil Shravan Krishna Sanka

Class ID – 25

Objective – The main objective of this programming is to
1. To count the frequency of words in the given input with the Map-Reduce Algorithm.
2. To count the frequency of words given in a text file that starts with letter ‘a’.

Configurations –
1. Create a new file and add the JAR files using the following steps.
*create new java project &gt; Add external libraries &gt; usr &gt; lib &gt; Hadoop (All Hadoop libraries)
*Add external libraries &gt; usr &gt; lib &gt; Hadoop &gt; client &gt; (All Hadoop libraries) &gt; finish.

2. Export the project as JAR file using following steps
*Rightclick on ProjectName &gt; Export &gt; java &gt; jar file&gt; browse &gt; finish.

Feature Steps –
Case 1:
To count the number of words, we have a WordCount class. The Map-Reduce Algorithm has two
functions- Mapper function and Reducer function. In the Mapper function, the words in the input are
taken and key pairs are formed. The Key pairs are given to the reducer function. In the Reducer function,
the words are shuffled, Word Count is done. The output is the frequency of the words repeated in the
input.
Input given –

Output-

Case 2:
This is similar to Case -1, but here the frequency of words starting with letter ‘a’ is counted. We have
Mapper and Reducer functions. In the Mapper functions, all the words are checked whether the letter
‘a’ is present as the starting letter. If the letter ‘a’ is found, all those words form a Key-Value pair. In the Reducer function, the words are shuffled, Word Count is done and output is displayed.

Inputs given –

Case 3:(BONUS)
In this case we create an input file with a set of numbers as numbers.txt file. We use the wordcount program to filter out the
Output-