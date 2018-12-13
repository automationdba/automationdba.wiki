#  DBAWebmenu
# https://automationdba.herokuapp.com/
# (Automation for Oracle DBA Monitor task)


## Scope
 ●	Freeware django based web application which is useful  to Oracle Database administrator

 ●	Template based various Oracle database related report generates which helps during production/operational support  to Oracle Databases


## Overview

●	Collection of Oracle database sql script which can be executed thru DBAWebmenu application

●	Most repetitive Oracle database related operational task included 

●	Most efficient when prompt database action required 

●	Provide key information during troubleshot/root cause analysis 

●	Ideal during Oracle database Performance tuning analysis 

## Getting Started (Installation steps)  	

	Description	Action
1.		Install Python 3.6.3 and above version	download  from  below link and install software https://www.python.org/ftp/python/3.6.3/


2.		Install Virtual environment for isolation of application specific libraries  Pip3 install virtualenv virtualenv   <env_name>

3.		Activate virtual environment 	Windows:   <env_name>/Scripts/activate Linux:  source <env_name>/scripts/activate

4.		Uninstall existing package	pip3 uninstall dj-database-url Django django-globals django-mysql gunicorn psycopg2 pytz whitenoise

5.		Install application related required packages	pip3 install dj-database-url==0.4.2  Django==2.0.2 django-globals==0.3.2  psycopg2==2.7.3.2 pytz==2018.7 whitenoise==3.3.1 

6.		copy the application source code to the target/project folder 	git clone https://github.com/automationdba/automationdba.git Note : git should be pre-installed
7.		Create super user/admin for application administration 	cd  automationdba Python manage.py createsuperuser and enter required information like username, password and email id
8.		Run the application 	run the application by executing below command python manage.py runserver
9.		Access the application url locally	http://127.0.0.1:8000/

10.		Check database remote connectivity 	tnsping <remote_db_name> Note: if oracle client not installed then go to next step 
11.		Install Oracle instant client	Download from https://www.oracle.com/technetwork/database/database-technologies/instant-client/overview/index.html Note: Only install if Oracle client/database not installed

12.		Validate database remote connection    	sqlplus user/password@tns-string
13.		Add database user details in application 	http://127.0.0.1:8000/admin add userid,email,username,status entry in dbaloginuser table Note;  Db userid field of this table  and database user should be same

14.		Application Home Page	http://127.0.0.1:8000/homepage 


## Running the Application testing from local server

●	Click the login link http://127.0.0.1:8000/loginpage 

●	Provide your database credentials include database connect string, userid and password.

●	There are more than 40 different Oracle database related task exist. Select the desired task.

●	Input DB Connect string as Oracle database tns connection string

●	Follow the other input and click Run Option.

●	SQL query based html report generates in new window.

●	There are almost 50+ various report can be generated thru this application. Such report helps during identify the Database related performance issues.

### FAQ (Scenario based installation and run the application)

Question	Answer
I would like to install dbawebmenu application in windows folder c:\oracle. As per the installation task, I have already downloaded python version 3.6.3 and installed at c:\python\python36 directory. Also, Oracle database name as ora12c remotely accessible with command sqlplus loadtest/loadtest@ora12c from c:\oracle folder. Moreover, loadtest database user already having DBA privileges.
Now, I would like to generate AWR report for analysis of performance tuning issues. Could you please help me to extract report from this dbawebmenu application?
		You need to follow below steps first time for application installation and setup.
Open Command Prompt(Admin) and execute below command
	cd c:\oracle
	c:\python\python36\Scripts\pip3 install  virtualenv
	virtualenv c:\oracle\venv
	cd c:\oracle\venv\Scripts
	activate
	(venv) cd c:\oracle
	pip3 uninstall dj-database-url Django django-globals django-mysql gunicorn pytz whitenoise
pip3 install dj-database-url==0.4.2  Django==2.0.2 django-globals==0.3.2  gunicorn=19.7.1 
psycopg2==2.7.3.2 pytz==2018.7 whitenoise==3.3.1
	pip3 list
	git clone https://github.com/automationdba/automationdba.git c:\oracle\
	cd c:\oracle\automationdba
	python manage.py createsuperuser and provide admin username, password and email address. 
	python manage.py runserver

Application configurations

Go to  admin page http://127.0.0.1:8000/admin and add same database user in dbaloginuser table. in this case, userid  as loadtest should be entered in this table. Addd additonal details like email,username,user status as "Active" and comments. 
Go to http://127.0.0.1:8000 which is home page.
Click on Login(Left side panel) or http://127.0.0.1:8000/loginpage
Provie input as ora12c as Database tns, loadtest as Database Login user id and loadtest as Login Password and click Login button.
Now, go to the DBA Menu task(Left side panel) or http://127.0.0.1:8000/dbamenus/
Click 27. Awr report for single/multi snap comparison  or http://127.0.0.1:8000/dbamenu/27
input as ora12c againt DB Connect String, for Single Instance Snap choose AWR -Single Snap , enter instance id as  1 for single instance. 
Also, enter start snap id and end snap id if you know else click awrsnapid button to get required start and end snap details and finally click to Run button.
After few seconds, awr report will be generated in new tab/window.
I am production DBA and required to connect multiple database frequently. As per DBAMenu application, I already logged in as user loadtest for the database ORA12C. Now, if I want to check tablespace utilization report for other database say ORCL then how I can proceed?
	If you already connected with diff database (here ORA12C) then if your userid and password same for other database (here ORCL) then no need to login again. You can directly go to the option 33
and provide DB Connect String as ORCL and input required tablespace name and click Run button. Tablespace utilization report will be generated in new tab/window. But in case userid and password not same both databases (ORCL and ORA12c) then you need to logout first from ORA12C and login again to ORCL with userid, password and then go to the option 33.

For my daily task, I used to connect different database with same DBA Account whose userid and password same for all the databases. So, every time I need to logout and login back to the required database or I can directly select different database name against DB Conn String and generate the report?	Most of the cases, we generally have dedicated dba account for performing DBA task. Database username mostly same for all the database which we support. Also, assume that userid and password same for most of the databases. In this scenario, no need to logout and login frequently but only change database connect string (tns).
I am not able to login with my credentials in this application but able to connect sqlplus with userid/password.	Probably, your userid not inserted in dbamenu application. First admin need to login http://127.0.0.1:8000/admin/  and add details in table dbaloginuser then only you can able to generate the report. Also, status field of dbaloginuser table should be "Active".
Can you explain how two layer of authorization works in this application?
	First level of authorization - User should be exist in dbaloginuser table and Second level of authorization - same User should be exist in database which need to connect.





