# AI-Powered Recipe Inventory Management System

## Project Overview

This project is a full-stack web application designed to manage recipes and kitchen inventory efficiently. The system allows users to create, manage, and analyze recipes while keeping track of available ingredients in an inventory database.

The application was developed using a modern web architecture consisting of an Angular frontend, a Node.js backend API, and a MongoDB database.

In addition to standard CRUD functionality, the system integrates external APIs for AI-powered recipe analysis and multilingual translation of recipes.

---

## ⚠️ Source Code Availability

This project was originally developed as part of a university coursework assignment. 

Due to academic integrity policies, the source code cannot be publicly shared. However, this repository provides a detailed explanation of the system architecture, features, and technologies used in the implementation.

The purpose of this documentation is to demonstrate the design and technical implementation of the project.

---

## System Architecture

The application follows a standard full-stack architecture.

Angular Frontend  
↓  
REST API  
↓  
Node.js / Express Backend  
↓  
MongoDB Database  
↓  
External APIs (AI + Translation)

The frontend communicates with the backend through HTTP services, while the backend handles business logic and database operations.

---

## Technologies Used

Frontend:
- Angular
- TypeScript
- Bootstrap

Backend:
- Node.js
- Express.js

Database:
- MongoDB

Cloud Deployment:
- Google Cloud Platform Virtual Machine

External APIs:
- AI API for recipe health analysis
- Google Cloud Translation API for multilingual translation

---

## Key Features

### Authentication System
- User registration and login
- Credential validation
- Protected routes using authentication guards

### Recipe Management
- Create, edit, view, and delete recipes
- Recipe detail pages with ingredient lists and instructions
- Form validation for recipe inputs

### Inventory Management
- Track ingredients and stock levels
- Monitor expiration dates
- Create and update inventory items

### Dashboard
- Displays system statistics
- Shows number of recipes and inventory items
- Provides quick navigation to common actions

---

## AI Recipe Health Analysis

An AI integration feature allows users to analyze the nutritional quality of recipes.

When a user selects the **Analyze Health** option, the system sends the recipe ingredients to an AI API. The AI evaluates the ingredients and returns suggestions for improving the recipe’s nutritional value.

Example suggestions include:
- replacing high-fat ingredients
- recommending healthier alternatives
- highlighting nutritional concerns

The results are displayed in the user interface as recommendations.

---

## Multilingual Recipe Translation

The system integrates with the Google Cloud Translation API to translate recipe instructions and ingredient names into multiple languages.

Users can select a preferred language and the system dynamically translates the recipe content while preserving formatting and quantities.

---

## Deployment

The application was deployed on a Google Cloud Platform Virtual Machine.

Deployment steps included:

1. Creating a virtual machine instance
2. Installing Node.js and Angular CLI
3. Installing and configuring MongoDB
4. Deploying the backend API
5. Building and serving the Angular frontend
6. Configuring network access through the VM's external IP

---

## Learning Outcomes

Through this project I gained experience in:

- full-stack web development
- REST API design
- Angular component architecture
- backend development with Node.js and Express
- database design using MongoDB
- integrating external APIs
- deploying applications in cloud environments

---
