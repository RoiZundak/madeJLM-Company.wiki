<h1>User Manual - Developer Users</h1>

##About ActiveC
The product is an active assignment solution. it's purpose is to improve job-searching for Hi-tech Students and Companies in Jerusalem.     
The product will work in the Internet environment optimized for all browsers on desktop computers and laptops.
Once you are Registered, you will be provided with a link to our app. 


###Libaries
All the project sit's on:
* **ActiveC** Folder --> **V0.1** Folder --> Finaly you can go to **index.html** File
On this file you can see:
* Our **Font** it's free font that we download from the internet -> **Quicksand-Regular**.
* You can also change our favicon from there-> **favicon-96x96.png**.
* Last thing that sits on this file is the all the includes for our website.

**comp_sql_querys.php**
*On this file you can see all our logic of the web,first we connect to our DB, after it you can see all the functions:
there is some functions with SQL quires for example,simple query is to filter by who have linkedin:
**SELECT * FROM student WHERE linkedin<>'' ORDER BY profile_strength DESC**.
*you can see also the **profile_strength** the is the weight function for all student, each student have his own grade for it, in this PHP file we have 12 function, if u want you can see inside.

* **css Folder:**
*In this folder we have 3 CSS files, most important is the **main.css**.
* **img Folder:**
*In this folder we have all the image files, our profile pictures,logo and more..
* **js Folder:**
*In this folder we have just one javascript file, all the directions 




###Connect to DB
If you want to know how we connect to our DB you can navigate to