Name : Nikhil Shravan Krishna Sanka

Class ID : 22

### Aim : 
1. Install Sqoop.
2. Use Sqoop to import and export mySQL tables to HDFS.
3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
4. Perform three queries from databases.

## Part 1
* Create a database with name 'db1'.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/1.JPG)

* Create a table 'acad' and insert values into it.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/2.JPG)


* The output of the table is as below.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/3.JPG)



* Importing the table into HDFS.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/4.JPG)



* Listing the files on the Hadoop file system.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/5.JPG)



* Importing into target directory.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/6.JPG)



* Creating a table employee.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/7.JPG)



* Export the table employee from Hadoop file system to mySQL.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/8.JPG)



* Display the employee table.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/9.JPG)


***
## Part 2 
* Start hive
* Create table part2 in mySQL.

* Import the part2 table from mySQL to hive.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/1.JPG)


* Show and describe tables.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/1.JPG)

* Display the table part2.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/2.JPG)
* Create a table 'emp' in hive, and load the data from acad table.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/3.JPG)

* Use the hadoop ls command to find the location of the emp table.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/4.JPG)

* Create another table 'empNew' to be used as target table.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/5.JPG)

* Export the table from hive to mySQL using sqoop to empNew.



* Display the exported table empNew.



***
## Part 3
* I am first creating a SQL table part3, and loading the shakespeare.txt data into the table.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/6.JPG)

* Now I shall import the part3 table into the hive.


* Show tables command results shows that the part3 is imported successfully into hive.



* In order to perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/7.JPG)

* Command and its respective result to perform statistics on the data.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/8.JPG)

* Command and the output to perform wordcount on the data.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/9.JPG)

* Command and output to identify patterns.


***
### References : 
* https://www.tutorialspoint.com/sqoop/sqoop_quick_guide.htm
* https://dzone.com/articles/sqoop-import-data-from-mysql-to-hive