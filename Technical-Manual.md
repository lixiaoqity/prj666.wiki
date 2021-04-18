# Maintenance Manual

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

## How to deploy website
In order to deploy the website, it is best to follow Microsoft's deployment guidelines.
[Create a Node.js web app in Azure](https://docs.microsoft.com/en-us/azure/app-service/quickstart-nodejs?pivots=platform-windows)
This will give a quick overview of creating a web app and deploying it onto Azure.
The main steps are:
1. Create a Azure account
2. Create a new web app server
3. Using Visual Studio Code and with the root directory of the project open, install the Azure extension.
4. Sign in to the Azure extension on Visual Studio Code.
5. From there, deploy the backend first.
6. Deploy the frontend.
