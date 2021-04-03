Welcome to the prj666 wiki!

## [User Manual](https://github.com/lixiaoqity/prj666/wiki/User-Manual)

* Main features of website
* User features
* Website layout
##  [Admin Manual](https://github.com/lixiaoqity/prj666/wiki/Admin-Manual)

* Admin features

## [Maintenance Manual](https://github.com/lixiaoqity/prj666/wiki/Maintenance-Manual)

## Hosting environment

This website can host at any Linux machine. For our development envirment, we use Ubuntu 18.04 which hosting at Azure. The database is a MySQL(mariadb) relational database which is host on the Ubuntu server.

To setup the domain name, please go to your domain admin webpage, make the A Record point to the Ubuntu server's public address which can be found on the host website.

## Architecture MVC

## Methodology Class diagrams

## Database overview ERD diagrams

## Website tech stacks
We use Nodejs as our backend, Angular as frontend, MySQL database.

## How to setup website

To setup this website, 
    - Install mysql and setup the database.
    - Make sure the firewall is setted up and port 80 is open.
    - clone the code to the server
    - Start the backend: `cd backend && npm install && npm start`
    - Start the frontend: `cd frontend && npm install && ng serve`


