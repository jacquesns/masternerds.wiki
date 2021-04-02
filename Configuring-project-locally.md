# SETUP Docker

-Created an account on [https://www.docker.com/get-started"https://www.docker.com/get-started](https://www.docker.com/get-started"https://www.docker.com/get-started)

-Install Docker

FOR MYSQL 8
In a terminal do:

-Download image:
    `docker pull mysql/mysql-server:8.0.23`

-Run docker
  `docker run -it --name mysql-server-8 -e MYSQL_ROOT_HOST=% -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 -d mysql/mysql-server:8.0.23`

-Make sure Docker is started (Check Docker application. If not force the start in the application)

-For Mysql8 it’s necessary to do a change regarding user authentication.
Open a new terminal
If using Docker do:

`ALTER USER root IDENTIFIED WITH mysql_native_password BY 'root';`
If not do:
`ALTER USER ‘root’@‘localhost' IDENTIFIED WITH mysql_native_password BY ‘root’;`

-Go to the application and run the project with flyway=true to have tables created and scripts running.

-Stop the application.
 Change  flyway=false 
 Run the application again 