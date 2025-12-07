DoConnect - Q&A Capstone Project

DoConnect is a comprehensive Question and Answer platform (similar to StackOverflow) built using Java Spring Boot Microservices. It allows users to post technical questions, provide answers, chat with other users, and receive email notifications. It features a robust Admin portal for content moderation and user management.

🚀 Tech Stack

Backend: Java 17, Spring Boot 3.3.x

Microservices: Spring Cloud Netflix Eureka, RestTemplate

Frontend: JSP (JavaServer Pages), JSTL, CSS (Modern Dark Theme)

Database: MySQL 8.0

ORM: Spring Data JPA / Hibernate

Build Tool: Maven

Email: JavaMailSender (SMTP)

🏗️ Microservices Architecture

The application is divided into 4 distinct services:

Service Name

Port

Description

Eureka Server

8761

Service Discovery Server (Registry)

User Service

8081

Core logic for Users, Questions, Answers, Chat, and Search.

Admin Service

8082

Admin dashboard for approvals, user management, and moderation.

Email Service

8083

Independent service for sending email notifications.

✨ Features

👤 User Module

Authentication: User Registration and Login with Email alerts.

Q&A: Post questions (Frontend, Backend, Database, etc.) and post answers.

Search: Filter questions by topic keywords.

Chat System: Persistent database-driven chat with other users.

Dashboard: View approved questions, profile details, and status.

🛡️ Admin Module

Moderation: Approve or Delete pending questions.

Answer Review: Approve pending answers before they go public.

User Management: View all users and Toggle (Block/Unblock) access.

Dashboard: Real-time overview of pending items.

⚙️ Setup & Configuration

1. Database Setup (MySQL)

Ensure MySQL is running. Create a database (e.g., doconnect_db).
Update the application.properties in User Service and Admin Service:

spring.datasource.url=jdbc:mysql://localhost:3306/doconnect_db
spring.datasource.username=YOUR_MYSQL_USERNAME
spring.datasource.password=YOUR_MYSQL_PASSWORD


2. Email Setup (Gmail)

Update application.properties in Email Service:

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=YOUR_GMAIL_ADDRESS
# Use a generated App Password, NOT your login password
spring.mail.password=YOUR_16_DIGIT_APP_PASSWORD


🏃‍♂️ How to Run

IMPORTANT: Services must be started in this specific order to avoid connection errors.

Start Eureka Server

Run EurekaServerApplication.java

Wait until started (Visit http://localhost:8761 to verify).

Start Email Service

Run EmailServiceApplication.java

Wait for it to register with Eureka.

Start User Service

Run UserServiceApplication.java

This will create the database tables automatically.

Start Admin Service

Run AdminServiceApplication.java

🧪 Application URLs

User Portal: http://localhost:8081/login

Admin Portal: http://localhost:8082/admin/login

Eureka Dashboard: http://localhost:8761

📸 Usage Guide

Register a User: Go to User Portal and create an account. You will receive an email notification upon login.

Ask a Question: Post a question. It will not appear immediately.

Admin Approval: Login to Admin Portal. Go to "Pending Questions" and click Approve.

Answer: User can now view the question and post an answer.

Admin Answer Approval: Admin must approve the answer via "Manage Answers".

Chat: Users can click the "Chat" button on the dashboard to message other registered users.

⚠️ Troubleshooting

"Connection Refused": Ensure Eureka Server is running FIRST.

"Authentication Failed" (Email): Check your Gmail App Password in email-service. Ensure no spaces are in the password string.

JSP Not Found: Ensure you run the application via Eclipse/IntelliJ as a Spring Boot App, or ensure tomcat-embed-jasper dependency is in pom.xml.
