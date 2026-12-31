---
layout: post
title: "Using Windows Integrated Authentication with VMware App Volumes"
date: 2019-09-20 12:00
last_modified_at: 2026-12-31 18:00
---

**Update 31/12/2026:** I originally said you can't make a SQL Server login for a 
Computer Object. You can, just not by searching for it in SSMS.

When installing App Volumes using a external MS SQL Server you are faced with 
the question of what authentication method to use, Integrated or SQL Server.

Integrated is always preferred however there's a catch, the installer says it'll
use the server's SYSTEM account, so that means something like `DOMAIN\SERVER$`.

The search box in SQL Server Management Studio won't find Computer Objects, so 
there's 2 ways of doing it.

# One server: use the computer account

Create the login with T-SQL instead of the GUI, swapping in your own domain, 
server and database names:

```sql
CREATE LOGIN [DOMAIN\SERVER$] FROM WINDOWS;
USE [AppVolumes];
CREATE USER [DOMAIN\SERVER$] FOR LOGIN [DOMAIN\SERVER$];
ALTER ROLE db_owner ADD MEMBER [DOMAIN\SERVER$];
```

# Multiple servers: use a group

Easier to manage if you have more than one App Volumes server:

* Create a Security Group
* Add the server(s) to the Security Group
* Restart the server(s) so they pick up the new group membership
* Create a Login for the Security Group and assign it permission on the database
