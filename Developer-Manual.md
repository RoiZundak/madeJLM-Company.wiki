<h1>Developer Menual</h1>

##About ActiveC
The product is an active assignment solution. it's purpose is to improve job-searching for Hi-tech Students and Companies in Jerusalem.     
The product will work in the Internet environment optimized for all browsers on desktop computers and laptops.
Once you are Registered, you will be provided with a link to our app. 

### main concepts you need to know : 
* languages: Html5, javascript (jquery prefred), Bootstrap (collapse functionalty mainly), Ajax (XmlHttp), php, and SQL(mySql syntax).    
* Anjularjs at a basic level (re-touting and ng-views/scopes)
* client-server configuration. 

###Libaries
All the project sit's in:
* **ActiveC** Folder --> **V0.1** Folder here is a breakdown...

* **V.01 Folder**    
this is the main code folder, it contains all the below folders, and also these files:      
Our **Font** it's free font that we download from the internet -> **Quicksand-Regular**.     
Our favicon icon -> **favicon-96x96.png**.    
Our Licence -> "LICENCE".    
Our one-time loaded page-> "index.html" in it you can see :
  * All the includes for our website(see list below).
  * Angularjs ng-views for header, footer, and main partitial sections.
  * As this is the main page , you can see here that we block non-Chrome browsers.

* **css Folder:**
In this folder we have 2 CSS file,named "main.css" , all of our css code is in there And "sweetalert.css" for alerts(see includes list).
* **img Folder:**
In this folder we have all the image files, our profile pictures,logo and more..
* **js Folder:**
  * In this folder we have 3 javascript file, named "main.js" in it there is all the angularjs code
    -mark that for each new page you create, you should add ".when" line in the $routeProvider.
  * "sweetalert.min.js" and "sweetalert-dev.js" for alerts(see includes list).
* **partitials Folder:**    
In this folder we have all the pages that are visiable to companys. these include 404 pages, main page, login & logout, etc.
* **templates Folder:**
In this folder we have all the pages that are visiable to Admins. these include  login & logout, and the main admin page -"adminBasic". The folder also contains the header and footer for the entire website.

###comp_sql_querys.php
* On this file you can see all our logic of the website,first we connect to our DB, after it you can see all the functions:
there is some functions with SQL quires for example,simple query is to filter by who have linkedin:
SELECT * FROM student WHERE linkedin<>'' ORDER BY profile_strength DESC.
* You can see also the **profile_strength** the is the weight function for all student, each student have his own grade for it, in this PHP file we have 19 function, if u want you can see inside.
Each function that involves cnnecting to the DB, should be writen here , if you must use Xmlhhtp object to call them.
please do not change any function number-id as it may cause the function to fail.    
  * function 1 = show student id .receives the id of the student in the $_GET method, should be named 'q'.
  * function 3 = filter linkedin,return all the students that inserted a linkedin link, dosen't receive parameters.
  * function 4 = clear all filters , will return all students, dosen't receive parameters.
  * function 5 = add new company, Admin function, recives 3 fields with "post" method, 'username','e_mail','password'.
  * function 6 = Delete company, Admin function, recives 1 fields with "post" method, 'row_id'.
  * function 7 = show all companys, Admin function , prints all company in a table format,ordered by counter_enters field.
  * function 8 = Change company user password , for 'forget password',  recives 4 fields with "post" method, 'new_pass','new_pass_conf','e_mail', 'type_b".
  * function 9 = opens the skill filter , also validates input , and controlls input sending to function 10.
  * function 10 = get all students with a specific skill/s, recives the perivously created form with 'post' method, each input in that form that starts 'skill_' will contain a new skill to be searched for, in the following format:
input name = skill_[skillname] and input value = number of years of knowlage.exm. skill_html='3'.
  * function 11 = increament student contact counter, receives the id of the student in the $_GET method, should be named 'q'.
  * function 12 =  Change company user password ,Admin function , recives 2 fields with "post" method, 'row_id_reset','new_pass'.
  * function 13 = list all students, Admin function,  prints all student in a table format.
  * function 14 = remove student, Admin function, recives 1 fields with "post" method, 'student_id'.
  * function 15 = change student status, Admin function, recives 2 fields with "post" method, 'std_id','state_op'(0 or 1).
  * function 16 = add new skill, Admin function, recives 1 fields with "post" method, 'skill_name'.
  * function 17 = top 10 companys (by number of logins), Admin function, return a table of 10 companys , that have the highest value in the "counter_enters" field.
  * function 18 =  top 10 student (by number of contacts - see function 11 ), Admin function, return a table of 10 student, that have the highest value in the "counter_contact" field.
  * function 19 = deactivated students, Admin function, return a table of all the students who deactivated their accounts, shows their reason.
  * function 20 = deactivated students, Admin function, shows the last 10 students who deactivated their accounts, shows their reason.


note - any function which returns mulitpule students will return the ordered by Profile_strength field Desc exept for Admin functions.     

###Includes: 
these are the our externaly imported libraries:    
1. Bootstrap v 3.2.0/3.3.6    
2. Jquery v 1.12.2     
3. [Sweetalert](http://t4t5.github.io/sweetalert/ "github link") custom alerts     


###Connect to DB
If you want to know how we connect to our DB you need require (once) the file in php/db_connect.php.
then create a new variable $databaseConnection , which catches "connect_to_db()" return value. 