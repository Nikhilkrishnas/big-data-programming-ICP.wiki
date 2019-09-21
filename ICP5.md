Name : Nikhil Shravan Krishna Sanka

Class ID : 22

### Aim : 
1. Install Sqoop.
2. Use Sqoop to import and export mySQL tables to HDFS.
3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases.
4. Perform three queries from databases.

## Part 1
* Create a database with name 'db1'.



* Create a table 'acad' and insert values into it.



* The output of the table is as below.



* Importing the table into HDFS.



* Listing the files on the Hadoop file system.



* Importing into target directory.



* Creating a table employee.



* Export the table employee from Hadoop file system to mySQL.



* Display the employee table.



***
## Part 2 
* Start hive
* Create table part2 in mySQL.

* Import the part2 table from mySQL to hive.



* Show and describe tables.



* Display the table part2.


* Create a table 'emp' in hive, and load the data from acad table.



* Use the hadoop ls command to find the location of the emp table.



* Create another table 'empNew' to be used as target table.



* Export the table from hive to mySQL using sqoop to empNew.



* Display the exported table empNew.



***
## Part 3
* I am first creating a SQL table part3, and loading the shakespeare.txt data into the table.



* Now I shall import the part3 table into the hive.


* Show tables command results shows that the part3 is imported successfully into hive.



* In order to perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.



* Command and its respective result to perform statistics on the data.



* Command and the output to perform wordcount on the data.


* Command and output to identify patterns.


***
### References : 
* https://www.tutorialspoint.com/sqoop/sqoop_quick_guide.htm
* https://dzone.com/articles/sqoop-import-data-from-mysql-to-hive