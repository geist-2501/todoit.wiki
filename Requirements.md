This is not a formal requirements list, just a file for me to ramble, and to be something for me to stick to.

As a simple to do app, there should be;

 - Users, with password and email authentication.
 - Teams consist of users.
 - Each user can create a list of tasks to do, accessible to the team.
 - Tasks have a priority, title and comments.
 - A comment is made by a user within the team.

Backend written in ASP.NET.

Frontend written in Blazor.

Database is PostgreSQL.

I will containerise the frontend and backend server. The database will live on AWS RDS, and the containers will be deployed via either EC2 or EKS.