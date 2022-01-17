## Problem Statement

- On the provided server, download the provided application binary and run it as a service.
- Try to list out the directory content if we are able to list it or not.
- Setup nginx as webserver and customize the configuration to stop directory traversal.
- Deploy the patched version of the application and remove nginx from in-between.
- Install MySQL on the same server for SQL-based applications.
- Setup another SQL-based application and try to inject SQL query.
- To remediate SQL injection-based application, deploy the patch version of it.

**Directory Traversal Application**

Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/directory-traversal

Patched Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/directory-traversal-patched

**SQL Injection Application**

Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/sql-app

Patched Application - https://github.com/OT-TRAINING/DevSecOps/releases/download/v1.0/sql-app-patched