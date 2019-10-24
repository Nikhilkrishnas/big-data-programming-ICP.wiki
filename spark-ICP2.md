Name : Nikhil Shravan Krishna Sanka

Class ID : 23

## Aim :

Write a MapReduce program to perform Merge Sort Algorithm.

## Procedure :

1. This algorithm is performed using the mapreduce algorithm.
2. The given input array is divided into two sub-arrays and merged after sorting is done.
3. We use two functions to perform this, mainly merge() and mergesort().
4. Splitting of the array is done based on the middle value of the array, and then sorted later on, which is basically the mergesort() method.
5. The merge() method is used to combine all the split up arrays.
6. Here, a single array is considered as an input. This input array is then parellelised, followed by the defined functions.
7. Initially, a midpoint is found by dividing the first and last index numbers by 2. The mergesort() function is called for each of the sub-array obtained. Then the split arrays are created and sorted. The element which is the least than the other element will be inserted into the merged array using the merge() function.

## Merge Sort :

1. Here we are providing the input in an array and the mergesort() function divides the array into halves based on its middle value and then sorts them in a recursive method. The merge() function sorts the elements in the arrays.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-2/Nikhil'sICP2/Documentation/1.JPG)

2. The output as a sorted array after we perform the mergesort operation on the input array.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/SPARK-ICP-2/Nikhil'sICP2/Documentation/2.JPG)

