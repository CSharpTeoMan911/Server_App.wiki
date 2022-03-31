# Setting up MySQL Workbench
<br/>
<br/>

## MySQL Workbench Installation and Configuration
_________________________________________________

You need MySQL Workbench installed.<br/><br/>If you don't have MySQL Workbench installed download the MySQL Installer from: 
https://dev.mysql.com/downloads/installer/<br/><br/>
![2022-03-19](https://user-images.githubusercontent.com/87245086/159139743-9d0e6d46-baa5-4470-99e9-966bee88f946.png)
<br/>
<br/>
Download the MySQL Server from Servers, MySQL Workbench from Applications, MySQL Router from Applications and the Connector/Python from Connectors.
<br/>
Afterwards, follow every step that the installer prompts you to complete.
<br/>
<br/>
<br/>
Now go to Users and Privileges.
<br/>
<br/>
![2022-03-19 (1)](https://user-images.githubusercontent.com/87245086/159140002-18c59d31-a5f2-445a-80b4-1bc2de2474d5.png)
![2022-03-19 (3)](https://user-images.githubusercontent.com/87245086/159140036-f61b0041-650e-4d9e-929b-9d1c36f7a3cb.png)
<br/>
<br/>
<br/>
In the User and Privileges section, press the add an account button.
<br/>
<br/>
<br/> 
![2022-03-19 (4)](https://user-images.githubusercontent.com/87245086/159140048-e25de4ad-b543-44f1-8509-bf3129218557.png)
![2022-03-19 (5)](https://user-images.githubusercontent.com/87245086/159140084-042c43ce-56e6-4d61-befd-ea4526ef9777.png)
<br/>
<br/>
<br/>
Create an account with the name: student
<br/>
Set the password for the student account: User_Log_In
<br/>
<br/>
<br/>
<br/>
Go in the  Server_App repository and download the University_Records.mwb database file.
<br/>
<br/>
![2022-03-31](https://user-images.githubusercontent.com/87245086/161145831-1570ef7e-f256-4efe-847b-6c7997d2add7.png)
<br/>
<br/>
After you downloaded the database file, double click on it or right click on it and select open with MySQL Workbench.
<br/>
<br/>
<br/>
<br/>
![2022-03-19 (8)](https://user-images.githubusercontent.com/87245086/159140281-8924f0d6-e264-4e3b-85fc-4fa311208d0c.png)
![2022-03-19 (9)](https://user-images.githubusercontent.com/87245086/159140298-ac327535-5547-4886-a26d-dd0ac6dd3c99.png)
<br/>
<br/>
<br/>
<br/>
Choose the MySQL Model tab, click on the Database button and press forward engineer.
<br/>
<br/>
![2022-03-19 (10)](https://user-images.githubusercontent.com/87245086/159140357-6cf9084f-96af-4f17-ab1b-2931f4f8c394.png)
<br/>
<br/>
<br/>
<br/>
Follow the steps:
<br/>
<br/>
<br/>



![2022-03-19 (11)](https://user-images.githubusercontent.com/87245086/159140462-98a88be8-aa99-45d7-bbca-c9a2d0ccf5fb.png)
![2022-03-19 (12)](https://user-images.githubusercontent.com/87245086/159140467-7ef6a7e1-4a99-444e-8dd7-343f39a61d38.png)
![2022-03-19 (13)](https://user-images.githubusercontent.com/87245086/159140471-409736fc-6153-43a8-b274-e35c4727af93.png)
![2022-03-19 (14)](https://user-images.githubusercontent.com/87245086/159140477-5fdbb6c6-ce0a-488e-bf1b-d7de9d86fbaf.png)




## Python configuration
______________________________

In order for the Python application to communicate with MySQL Workbench,
you will need to do a PIP installation in the application's virtual
environment. The package that needs to be installed is the mysql python connector. 
Change the current directory to the application's current directory by typing `cd [application's-directory-name]`, then 
type in your terminal the `python pip install mysql-connector-python` or
if you are using the IDE's terminal or text editor's terminal type `pip install mysql-connector-python` without changing the directory.
<br/>
<br/>



