
# Software Requirements Specification (SRS)

## Table of Contents
1. [Introduction](#introduction)
   - [Purpose](#purpose)
   - [Scope](#scope)
   - [Definitions, Acronyms, and Abbreviations](#definitions-acronyms-and-abbreviations)
   - [References](#references)
   - [Overview](#overview)
2. [Overall Description](#overall-description)
   - [Product Perspective](#product-perspective)
   - [Product Functions](#product-functions)
   - [User Characteristics](#user-characteristics)
   - [Constraints](#constraints)
   - [Assumptions and Dependencies](#assumptions-and-dependencies)
3. [Specific Requirements](#specific-requirements)
4. [Appendix](#appendix)

---

## 1. Introduction

### 1.1 Purpose
The purpose of this document is to define the Software Requirements Specification (SRS) for the **SWE573 App**. This document provides an outline of the functional, non-functional, and design requirements to ensure the proper development and deployment of the system.

### 1.2 Scope
The **SWE573 App** allows users to create, view, interact with, and search for posts. It provides features such as:
- User registration and login.
- Post creation, editing, and deletion.
- Interaction features like commenting, voting, and showing interest in posts.
- A "Hot" page that displays posts sorted by interest count.
- Persistent storage and AWS-based deployment.

### 1.3 Definitions, Acronyms, and Abbreviations
- **SRS**: Software Requirements Specification.
- **CORS**: Cross-Origin Resource Sharing.
- **AWS**: Amazon Web Services.
- **EC2**: Elastic Compute Cloud.
- **Post**: A user-created content item that includes metadata, an optional image, and descriptive information.

### 1.4 References
- Docker Documentation: [https://docs.docker.com](https://docs.docker.com)
- AWS Documentation: [https://aws.amazon.com/documentation](https://aws.amazon.com/documentation)

### 1.5 Overview
This document covers the system's objectives, functionalities, and constraints. It ensures all stakeholders have a clear understanding of the project scope.

---

## 2. Overall Description

### 2.1 Product Perspective
The system is a standalone web application comprising:
- A frontend built with React.
- A backend API developed using FastAPI.
- A PostgreSQL database for data persistence.

### 2.2 Product Functions
The system provides the following functionalities:
- User authentication and session management.
- Post creation with optional metadata and images.
- Interaction features (comments, votes, interest toggling).
- Search functionality for posts.
- A "Hot" page displaying the most interacted-with posts.

### 2.3 User Characteristics
- **Users**: Users can register, log in, create posts, comment, vote, and search for content.


### 2.4 Constraints
- The system must be deployable on AWS EC2.
- Must handle at least 50 concurrent users without significant performance degradation.
- Backend must comply with CORS requirements for frontend communication.

### 2.5 Assumptions and Dependencies
- Users have access to a modern web browser.
- The system uses Docker for containerization.
- The server has persistent storage for images and database files.

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### 3.1.1 User Management
- Users must register with a unique username and password.
- Users can log in and maintain sessions.
- Users can log out and clear session data.

#### 3.1.2 Post Management
- Users can create posts with:
  - Title (required).
  - Description (required).
  - Metadata (optional): material, dimensions, weight, etc.
  - Tags with labels, descriptions, and links.
  - Uploadable image.
- Users can edit or delete their posts.
- Post creators can mark posts as "resolved."

#### 3.1.3 Interaction
- Users can comment on posts.
- Users can upvote or downvote comments.
- Users can toggle interest in posts, updating the interest count.

#### 3.1.4 Search
- Users can search posts by keywords in the title or description.

#### 3.1.5 Hot Page
- Displays posts sorted by interest count in descending order.

---

### 3.2 Non-Functional Requirements

#### 3.2.1 Performance
- System should respond to API requests within 500ms under normal load.

#### 3.2.2 Security
- User passwords must be hashed and securely stored.
- The system should comply with CORS for secure frontend-backend communication.

#### 3.2.3 Availability
- The system must have 99% uptime when deployed on AWS.

#### 3.2.4 Scalability
- Should handle at least 50 concurrent users.

#### 3.2.5 Persistence
- Use Docker volumes for persistent storage of database and images.

---

## 4. Appendix
- **Backend Framework**: FastAPI.
- **Frontend Framework**: React.
- **Database**: PostgreSQL.
- **Containerization**: Docker.
- **Cloud Deployment**: AWS EC2.
- **Environment Variables**: Used for backend URL configuration and sensitive data.
