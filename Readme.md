# Three-Tier Application Architecture on AWS (End-to-End Implementation)

## Introduction
A 3-Tier architecture is a structured setup for deploying web applications where the application is 
divided into three logical layers, each with a clear responsibility.

![image](/images/architecture.png)

## Presentation Tier
This is the user-facing layer. It receives HTTP requests from users and forwards them to the backend.  
In this project, the Presentation Tier is implemented using Nginx, deployed on an EC2 instance in 
a public subnet.

## Application Tier
This layer contains the business logic of the application. It processes requests coming from the web 
server and communicates with the database.  
Here, the Application Tier runs on Apache Tomcat with a Java-based web application (student.war) 
inside a private subnet.

## Data Tier
The Data Tier stores and manages application data securely.  
In this project, we use Amazon RDS (MariaDB) deployed in a private subnet, inaccessible directly 
from the internet.

## Why use 3-Tier Architecture?
• Strong security (private subnets protect backend & database)  
• High scalability  
• Clear separation of concerns  
• Easy maintenance & debugging  

---

## Step-by-Step Implementation

### Step 1: Log in to AWS
Log in to the AWS Management Console using your credentials and select the region:  
**us-east-1 (N. Virginia)**

### Step 2: Create a VPC
Create a Virtual Private Cloud with the name:  
VPC Name: **3Tier_VPC**  
CIDR Block: **10.0.0.0/16**  

This VPC will host all networking components of the application.

### Step 3: Create Subnets
Inside 3Tier_VPC, create three subnets.

**Public Subnet**  
Name: Public_Subnet  
Availability Zone: us-east-1a  
CIDR: 10.0.0.0/20  

This subnet hosts the Jump Server / Nginx server and has internet access.

**Private Subnet 1 (Application Tier)**  
Name: Private_Subnet_1  
Availability Zone: us-east-1b  
CIDR: 10.0.16.0/20  

This subnet hosts the Application Server (Tomcat).

**Private Subnet 2 (Database Tier)**  
Name: Private_Subnet_2  
Availability Zone: us-east-1c  
CIDR: 10.0.32.0/20  

This subnet hosts the Amazon RDS (MariaDB).

### Step 4: Internet Gateway & NAT Gateway

**Internet Gateway**  
Name: 3Tier-IG  
Attach it to 3Tier_VPC so that public resources can access the internet.

**NAT Gateway**  
Name: 3Tier_NAT  
Subnet: Public_Subnet  

This allows private subnets to access the internet securely (for updates, packages, etc.).

### Step 5: Route Tables

**Public Route Table**  
Name: main_RT  
Route: 0.0.0.0/0 → 3Tier-IG  
Associated Subnet: Public_Subnet  

**Private Route Table**  
Name: Private_RT  
Route: 0.0.0.0/0 → 3Tier_NAT  
Associated Subnets:  
- Private_Subnet_1  
- Private_Subnet_2  

![image](/images/Resource%20map.png)

### Step 6: Security Groups
Single Security Group Used  

You created ONE security group and attached it to:  
• Proxy_Server  
• APP  
• DB_Server  
• RDS  

![image](/images/SG.png)

### Step 7: Create RDS Database
Create an RDS instance with the following details:
![image](/images/RDS.png)

DB Identifier: rds-3tier  
Engine: MariaDB  
Instance Class: db.t4g.micro  
Subnet Group: Private_Subnet_2  
Public Access: No  

This ensures the database is fully private and secure.



### Step 8: Launch EC2 Instances

#### 1. Proxy Server (Public Subnet)
Instance Name: Proxy_Server  
Subnet: Public_Subnet (us-east-1a)  
Public IP: Enabled  

Role: Presentation Tier (Reverse Proxy)

Purpose:  
• Acts as the entry point for user requests  
• Receives HTTP traffic from the internet  
• Forwards requests to the application server using Nginx  

Software Installed:- Nginx  

This is the only server accessible from the internet.

#### 2. Application Server (Private Subnet 1)
Instance Name: APP  
Subnet: Private_Subnet_1 (us-east-1b)  
Public IP: Disabled  

Role: Application Tier (Backend Logic)

Purpose:  
• Hosts the Java web application  
• Runs Apache Tomcat  
• Processes requests forwarded by the Proxy Server  
• Communicates with the database using JDBC  

Software Installed:  
• Java (Amazon Corretto)  
• Apache Tomcat 9  
• student.war application  

This server is not directly accessible from the internet and can be accessed only via SSH from 
the Proxy Server.

#### 3. Database Server (Private Subnet 2)
Instance Name: DB_Server  
Subnet: Private_Subnet_2 (us-east-1c)  
Public IP: Disabled  

Role: Data Tier Support (Database Access Node)

Purpose:  
• Used as a database administration and testing server  
• Allows secure access to the RDS instance using MySQL client  
• Helps verify database connectivity and troubleshoot DB issues  

Software Installed: MariaDB  

Important:  
This server does NOT host the database itself.  
The actual database runs on Amazon RDS (MariaDB).

![image](/images/instance.png)

### Step 9: Configure Proxy_Server (Jump Server)

Install Nginx
```bash
sudo yum install nginx -y
```

Configure Reverse Proxy  
Edit:

    sudo vim /etc/nginx/nginx.conf

Add inside `server {}`:

    location / {
        proxy_pass http://<Private-IP-of-App-Server>:8080/student/;
    }

Restart Nginx:

    sudo systemctl restart nginx

![image](/images/Proxy_.png)

### Step 10: Configure Application Server

Install Java (Corrected)

    sudo yum install java-17-amazon-corretto -y
    java --version

Install Tomcat (Corrected)

    cd /opt
    sudo curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.115/bin/apache-tomcat-9.0.115.tar.gz
    sudo tar -xvzf apache-tomcat-9.0.115.tar.gz -C /opt

Tomcat Home:

    /opt/apache-tomcat-9.0.115


### Step 11: Deploy Application & JDBC Driver

Download Application

    cd /opt/apache-tomcat-9.0.115/webapps
    sudo curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/student.war

Download MySQL Connector

    cd /opt/apache-tomcat-9.0.115/lib
    sudo curl -O https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/8.1.0/mysql-connector-j-8.1.0.jar


### Step 12: Configure Database Connection

Edit:

    sudo vim /opt/apache-tomcat-9.0.115/conf/context.xml

Add:

    <Resource
    name="jdbc/TestDB"
    auth="Container"
    type="javax.sql.DataSource"
    maxTotal="50"
    maxIdle="10"
    maxWaitMillis="10000"
    username="admin"
    password="********"
    driverClassName="com.mysql.cj.jdbc.Driver"
    url="jdbc:mysql://rds-3tier.csz86uioouee.us-east-1.rds.amazonaws.com:3306/studentapp?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"/>


### Step 13: Start Tomcat

    cd /opt/apache-tomcat-9.0.115/bin
    ./shutdown.sh
    sleep 5
    ./startup.sh

OR

    ./catalina.sh stop
    ./catalina.sh start

Verify Tomcat Startup Using Logs

    tail -f ../logs/catalina.out

![image](/images/App_.png)

### Step 14: Database Setup

Since the DB_Server is in a private subnet, it must be accessed via the Proxy_Server.

Local → Proxy_Server → DB_Server → RDS

SSH into Proxy_Server

    ssh -i keypair.pem ec2-user@<Proxy_Server_Public_IP>

SSH from Proxy_Server → DB_Server

    sudo ssh -i keypair.pem ec2-user@<DB_Server_Private_IP>


Connect to RDS:

    mysql -h <RDS-ENDPOINT> -u admin -p

![image](/images/Screenshot%202026-01-30%20131008.png)

Create DB and table:

    CREATE DATABASE studentapp;
    USE studentapp;
    CREATE TABLE students (
      student_id INT AUTO_INCREMENT PRIMARY KEY,
      student_name VARCHAR(100),
      student_addr VARCHAR(100),
      student_age VARCHAR(3),
      student_qual VARCHAR(20),
      student_percent VARCHAR(10),
      student_year_passed VARCHAR(10)
    );


### Step 15: Verification Step

Open a browser and access the application using the Proxy Server public IP:

    http://<Proxy_Server_Public_IP>

![image](/images/Form.png)

![image](/images/output1.png)

![image](/images/output2.png)

✔ The application page should load successfully  
✔ Submit the form and verify that the data is saved  

Request Flow:

    Browser → Proxy_Server (Nginx) → APP (Tomcat/Java) → RDS (MariaDB)

If this works, the three-tier application is deployed successfully 



## Conclusion

This project demonstrates a fully functional AWS Three-Tier Architecture using:

• VPC (3Tier_VPC)  
• Subnets (Public_Subnet, Private_Subnet_1, Private_Subnet_2)  
• Internet Gateway (3Tier-IG)  
• NAT Gateway (3Tier_NAT)  
• EC2 + Nginx + Tomcat  
• RDS (rds-3tier)  

This setup closely mirrors real-world production architectures and builds a strong foundation in AWS networking, security, and application deployment.

