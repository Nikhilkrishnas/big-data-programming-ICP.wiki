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

* Showing databases

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/2.JPG)

 
Creating the table 'acad' and inserting the values into that table

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/3.JPG)


Importing the table from Relational Database to Hive By connecting using JDBC driver providing username and password 

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/4.JPG)



* Listing the files on the Hadoop file system with the default directory location.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/5.JPG)



* Importing into target directory i.e result (MYSQL to Hadoop)

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/6.JPG)


Showing the output in HUE

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/7.JPG)



* Export the table acad from Hadoop file system to mySQL.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/8.JPG)



* Display the 'acad' table in MYSQL.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part1/9.JPG)



## Part 2 
* Start hive
* Create table 'empl' in mySQL.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/icp5-1-4.PNG)

Displaying the table in mysql

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/icp5-1-5.PNG)

Importing from mysql to hive

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/icp5-1-6.PNG)

Displaying it in HDFS

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/icp5-1-9.PNG)

Showing it in HUE

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part2/icp5-1-10.PNG)



***
## Part 3
* I am first creating a SQL table files, and loading the shakespeare.txt data into the table.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/6.JPG)

 Command and the output to perform wordcount on the data.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/7.JPG)

* In order to perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.

* Command and its respective result to perform statistics on the data.

![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/9.JPG)


** Command and output to identify patterns.
![](https://github.com/Nikhilkrishnas/big-data-programming-ICP/blob/master/ICP5/Documentation/part3/8.JPG)




***
### References : 
* https://www.tutorialspoint.com/sqoop/sqoop_quick_guide.htm
* https://dzone.com/articles/sqoop-import-data-from-mysql-to-hive