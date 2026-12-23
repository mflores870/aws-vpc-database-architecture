# AWS VPC and Database Lab

## Overview

A guided cloud computing lab from my NETC-3302 coursework. I practiced setting up an AWS virtual private cloud (VPC) with public and private subnets, web servers, and a MariaDB database.

## What I practiced

- Setting up a VPC with two public and two private subnets.
- Configuring an internet gateway and security groups.
- Working with Apache web servers on EC2 and a MariaDB database in private subnets.
- Connecting to the database, inserting sample data, and checking query results.

## Lab evidence

### EC2 web servers

![Two EC2 web servers running with status checks passed; instance IDs hidden](ec2-web-servers.png)

The console shows two running web server instances. Instance IDs were removed for privacy.

### Database query

![MariaDB query returning three country records](countries-database-query.png)

The query returned three sample country records.

## Troubleshooting and lessons

Working through this lab reinforced how subnet placement, security group rules, and database connection details affect connectivity. When a connection fails, I would check the endpoint, port, and permitted source before changing settings.

## Skills demonstrated

AWS VPC, EC2, security groups, MariaDB, SQL, and basic cloud troubleshooting.

This was a guided educational lab. Screenshots have been cropped or redacted to remove account and instance identifiers.
