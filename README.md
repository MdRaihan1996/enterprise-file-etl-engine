# Enterprise File ETL & Data Transformation Engine

## 📌 Problem Statement

Organizations receive large raw flat files containing inconsistent spacing and unstructured data.
Manual processing leads to performance issues and data inconsistency.

This project automates:

- File ingestion
- Data cleaning & normalization
- Field validation
- Batch database persistence
- Structured output file generation

---

## 🏗 Architecture

Client → REST API → ETL Service → Validation Engine → MySQL DB → Output File

---

## 🚀 Tech Stack

- Java 17
- Spring Boot
- Hibernate (JPA)
- MySQL
- Lombok
- Docker
- Postman

---

## 📬 API Endpoint

POST /api/process-file

---

## 📊 Key Features

- Batch Processing (1000 records per batch)
- Space normalization
- Field extraction logic
- Exception handling
- Logging
- Clean layered architecture

---

## 📸 Screenshots

See /screenshots folder

---

## 📬 Postman Collection

See /postman folder
