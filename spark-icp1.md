Name : Nikhil Shravan Krishna Sanka

Class ID : 23

## Prerequisites:

1. Intellij Idea 2019.1.1

2. Install scala tools while installing Intellij Idea 2019.1

a) Create a project in scala and select SBT after that run a sample program

b) Set the hadoop home directory to (Drive_Letter)://winutils in the program

## Aim :

* Write a spark program with an interesting use case to perform MapReduce using two spark transformations and two spark actions.

## Procedure :

We used two transformations for this program:-

1. flatmap() is a one to many transformation. It will convert the line in our program into words. Each word will be treated as an individual element.

2. map() is a one to one transformation. In this program, we used this function to count the number of times the word is repeated.

The two actions we used for this program are

1. foreach() is an action which does not return any value, and is being applied on all the elements. In the program this function is used to store the outputlist.

2. take() returns an array of elements. output is returned by using this function.

Here an input text file is considered as input and is further split into words on the " " space.
One can change the " " to "," if their input words are separated by the character ','.

## PROGRAM -
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/1.JPG)

## INPUT -
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/inputfor1st.JPG)

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/001.jpg)

## OUTPUT -
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/3.JPG)

## SECONDARY SORTING -

### Secondary Sorting relates to sorting values associated with a key in the reduce phase. Sometimes, it is called value-to-key conversion. The secondary sorting technique will enable us to sort the values (in ascending or descending order) passed to each reducer.

## PROGRAM -
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/4.JPG)

## INPUT -
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/inputforsecondarysort.JPG)

## OUTPUT -
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/output1forsecondary%20sort.JPG)

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP1/output2forsecondary%20sort.JPG)

