# **Question-1**

Below steps were in sequence in DockerFile
  To create sqlserver in a container. I have used SQL server linux developer edition (microsoft/mssql-server-linux:latest). 
  Created DBScripts in a docker root conatiner /root/DBScripts
      Inside a DBScripts directory exectuted another .sh file includes 01-create-database.sql, 02-create-table.sql & 03-insert-data.sql
      
To build a container executed below cmd in site the directory in which docker file exists
    docker build -t sql3:dev .
    
docker images
  sql3                           dev       a9bbb98e74a7   4 days ago      1.35GB

To run the docker container using below command 
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=<mypassword>"  -p 1434:1433 --name sql3 -d sql3:dev
  
Check if the conaitner is running using docker ps -a
    a127c4c7df75   sql3:dev                       "/bin/sh -c '/bin/ba…"   4 days ago   Up 4 days   0.0.0.0:1434->1433/tcp   sql3
  
To connect to the server
  docker exec -it sql3 "bash"

To check if the inserted data exists in the server

USE testDB;
SELECT * FROM Test;
GO

  
The image has been pushed to docker hub: docker push vamsi1122/sqlimage:sql3
