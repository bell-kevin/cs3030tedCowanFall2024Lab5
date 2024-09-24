<a name="readme-top"></a>

# Lab 5: Database Loader

Introduction

Lab 5 is an opportunity for you to automate a common database administrator activity using Python. You are provided a small file containing person registration records. Each record contains information about the person and the class (which we are going to call 'courses') in which they are registered. You are to take this information and create two tables in a database using the Python scripting language.

The input file is in Comma Separated Values format (CSV) and the output is a SQLite3 database. Python provides support for both file types using plug-in modules.
Requirements

Your Python script shall be named dbload and be marked executable.

Usage: ./dbload INPUT OUTPUT

Your Python script shall read CSV file INPUT and create a SQLite3 database OUTPUT. In that database you will create two tables courses and people with the following attributes (please use these exact names and data types):

courses
        id (text)
        subjcode (text)
        coursenumber (text)
        termcode (text)

people
        id (text, primary key unique)
        lastname (text)
        firstname (text)
        email (text)
        major (text)
        city (text)
        state (text)
        zip (text)

A sample input CSV file is in your repo, called peopleregs.csv. Inspect it carefully to learn where the fields are located. The first six lines of that CSV file are reproduced below. Note that the lines are so long that they have been word-wrapped to fit on this page. Refer to the actual file for the exact layout. The order of the fields is as specified in the CSV header row, which is the first line of the file.

wnumber,firstname,lastname,email,major,course,termcode,city,state,zip

"W12502440","Kyra","Brennan","Kyra.Brennan684@mail.weber.edu","Computer Sci/Syst Integration","CS 4280","200910","Tooele","UT","84718"

"W12502440","Kyra","Brennan","Kyra.Brennan684@mail.weber.edu","Computer Sci/Syst Integration","CS 2450","200910","Tooele","UT","84718"

"W10693519","Makena","Watson","Makena.Watson779@mail.weber.edu","Non-Degree Seeking","CS 3230","200820","West Bountiful","UT","84139"

"W10693519","Makena","Watson","Makena.Watson779@mail.weber.edu","Non-Degree Seeking","MGMT 2400","200830","West Bountiful","UT","84139"

"W10693519","Makena","Watson","Makena.Watson779@mail.weber.edu","Non-Degree Seeking","CS 3540","200710","West Bountiful","UT","84139"

The following is true about all input files you will need to process:

    The field separator character is a comma. Double quote marks are used to enclose strings with imbedded spaces.

    There is one record for each class registration and there may be more than one registration per person.

    The people information is duplicated for each class registration by that person.

    The data is complete and in its proper format so (hopefully) no error checking should be required while reading the data.

    The first record of the CSV file is a typical CSV header record; skip over it.

    There should be no blank records in the CSV file.

    Two fields in the CSV file require explanation:

        Use the wnumber field in the CSV file as the ID field in both tables

        The course field in the CSV file is composed of the subject code and the course number. For example, course "CS 3030" is composed of the subject code CS and the course number 3030. Break it up using split(" ") as in this example (adapt this snippet to your code):

        coursedata = "CS 3030".split(" ")
        # coursedata[0] is "CS", coursedata[1] is "3030"

Hints

Suggested logic (and this is not the only way it could be done):

    I have placed a snippet of code that demonstrates sqlite3 Python code in your repo in the snippets folder.

    Issue an appropriate usage message and exit(1) if the user did not specify both the input CSV file and the output database file.

    Open the CSV file using try/except and print the exception and `exit(1)`if an error occurs.

    Open the database using try/except and print the exception and exit(1) if an error occurs

    Drop the two tables if they exist and create the two tables.

    For each record in the CSV file:

        skip the header record (the first record in the CSV file)

        attempt to retrieve the person from the people table using the wnumber

        if the retrieval fails, insert the person record into the people table

        insert the class record into the courses table

    exit(0) after all records have been added to the database

    The people table uses the ID field as a primary key; attempts to add duplicate people will result in an exception in SQLite3.

    Add comments to document your logic.

    Don’t forget to import modules sqlite3, csv and sys or you will have errors galore.

    Use /usr/bin/python3 for this lab.

Clone your private repo on github.com

In the assignment module in Canvas, find the link to the Canvas page entitled "Clone your Lab 5 Repo", click on it and follow the instructions.
Copy your private repo down to your Linux system

 git clone https://github.com/cowancs3030<SEMESTER>/lab5-YOURGITHUBUSERNAME

 cd lab5-YOURGITHUBUSERNAME

Write and test dbload

Fire up your favorite text editor, and update the header:

#!/usr/bin/python3
# (Your name)
# Lab 5 - Database Loader
# CS 3030 - Scripting Languages

(add your celestial code here)

	Test your program manually using the sample CSV file peopleregs.csv, BEFORE using cucumber. Cucumber likes to hide important error messages, syntax errors and crashes.

The sqlite3 utility can be used to verify the contents of your database file. Run you script with registrations.csv, creating test.db and then execute these commands to examine the contents of test.db.

./dbload peopleregs.csv test.db 
sqlite3 test.db ".schema" 
sqlite3 test.db -header "select * from people limit 10;" 
sqlite3 test.db -header "select * from courses limit 10;" 

	Execute your dbload with the sample CSV file and create database test.db
	Display the CREATE TABLE entries from test.db
	Display 10 records in the people table with a column header
	Display 10 records from the courses table with a column header

After you are convinced your code is correct, run cucumber to verify your progress:

cucumber

	cucumber randomly generates testfiles so you will want to run cucumber many, many times to verify your script’s operation.
Submit your assignment code for grading
	Remember, you must push your script in your private repo to github.com to receive any points, for all assignments in this course.

git add dbload
git commit -m"COMMIT MESSAGE"
git push origin master

Files created for this lab

    dbload

Grading

Here is how you earn points for this assignment:
FEATURES 	POINTS

Must-Have Features

Script is named correctly and found in its proper place in your private repo
	

5

Script is executable
	

5

Required Features

Script prints a “Usage:” statement and exits rc=1 if either the INPUT or OUTPUT files are not specified on the commandline
	

10

Script prints an error message containing the words “Error encountered” and exits rc=1 if the INPUTCSV file cannot be opened
	

15

Script prints an error message containing the word “Error encountered” and exits rc=1 if the OUTPUTDB file cannot be opened
	

15

Script exits rc=0 on successful completion
	

10

Script correctly defines the people table in the database
	

30

Script correctly defines the courses table in the database
	

30

Script adds the right number of people to the people table
	

40

Script adds the right number of courses to the courses table
	

40

Script add the correct person data to the people table
	

50

Script adds the correct courses data to the courses table
	

50

Grand Total
	

300

I didn't need the following, but I found them, just in case:

https://github.com/bandelin/CS3030---Scripting-Languages/blob/master/dbload

https://github.com/mickzeller/WSU-Assignments/blob/master/CS%203030%20-%20Scripting%20Languages/Lab%205/code/dbload


--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
