# https://automationdba.herokuapp.com/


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


## Oracle DBA Automation task list

1, Current session(SID/Username/OS-User/Module)

2, Session detail(SID)

3, SQL Current plan hash value(sql_id)

4, Long query(sql_id)

5, SQL Advisor(sql_id)

6, SQL text(sql_id)

7, Stale Stats for sql_id

8, Kill Session/Purge Plan Syntax (sid)

9, ASH report (SID)

10, Sql plan stats for sql_id from awr

11, Query Plan Change Daily report(days)

12, Table,Index stats detail

13, System wait event

14, High-CPU Sessions

15, Blocking sessions

16, Latch Wait event

17, Session Hist Top IO Query

18, Session Hist Top CPU Usage Query

19, Session Hist Top Obj Wait

20, Session History(blocked/wait time)

21, Session History(All sessions)

22, Session history include execution details

23, Query specific history sessions

24, ADDM report(Between date)

25, Archive Gap

26, Alert log contents

27, Awr report for single/multi snap comparison

28, Temp Tablespace space

29, Active All Sessions

30, Active DML Session

31, All Session(Active+Inactive+Sys)

32, Long Open(Active/Inactive) Transaction

33, Tablespace free space

34, Wait class,event,sql_id between snap

35, Undo space

36, ASM DiskGroup Details

37, ASM Disk Performance

38, RMAN Backup

39, Database Service Status

40, View History Log Files

99, Interactive Sql Monitor