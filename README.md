#  Car-Rev

A scalable and data-driven car review & recommendation platform developed as a university large-scale systems project.


Car-Rev is a multi-database platform designed to help users explore cars, read and write reviews, and receive personalized recommendations based on vehicle similarity and user behavior.

The project focuses on:
- scalable system design
- heterogeneous database integration
- recommendation systems
- real-time analytics
- traffic monitoring and anomaly detection

Developed in a team of 3 students as part of a large-scale data engineering project.



#  Architecture

The system uses a multi-database architecture where each database is optimized for a specific workload.

## MongoDB
Used as the primary datastore for:
- cars
- users
- reviews
- analytics data

### Why MongoDB?
- flexible schema
- efficient document storage
- suitable for high-read workloads
- easy embedding/linking strategies



## Neo4j
Used as a graph projection for recommendation algorithms.

### Responsibilities
- similarity matching between cars
- user-car interaction modeling
- graph traversal recommendations

### Recommendation logic
Recommendations are generated using:
- visited cars
- shared characteristics
- price similarity
- engine displacement similarity
- fuel/body/transmission similarities



## Redis
Used as an in-memory cache and analytics layer.

### Responsibilities
- cache frequently accessed data
- store last visited cars
- traffic monitoring
- suspicious activity detection
- review likes/reports counters



#  Main Features

## 👤 User Features
- register/login
- search cars
- review cars
- view other users
- personalized recommendations
- see last visited cars
- manage profile and reviews

##  Car Features
- advanced filtering
- detailed specifications
- ratings and reviews
- average used price/mileage analytics

##  Admin Features
- moderate reviews
- manage car models
- platform analytics
- suspicious traffic monitoring



#  Recommendation System

The recommendation engine combines:
- graph-based relationships
- user interaction history
- car feature similarity

Neo4j is used to efficiently compute relationships between:
- users
- cars
- characteristics



# Traffic Monitoring & Bot Detection

The platform includes a lightweight anomaly detection system based on:
- pages visited per second
- repeated suspicious behavior
- temporary banning policies

Redis is used for real-time tracking and expiration handling.



# Technical Highlights

- Multi-database architecture
- Eventual consistency design
- Graph-based recommendation engine
- Real-time caching strategies
- High-read workload optimization
- REST API backend
- Behavioral analytics



# Tech Stack

- Java
- Spring Boot
- MongoDB
- Neo4j
- Redis
- REST APIs
- Maven



#  Dataset

The project uses automotive datasets containing:
- car specifications
- pricing information
- production data
- reviews and analytics


# Team

Developed in a team of 3 students:
- Pietro Gemelli
- Riccardo Velasco
- Van Khai do


#  Repository

GitHub Repository:

https://github.com/gemellipietro01/Car-Rev


#  Future Improvements

- Machine Learning recommendation models
- NLP sentiment analysis on reviews
- Advanced analytics dashboard
- Docker/Kubernetes deployment


#  Academic Context

This project was developed for a university course focused on:
- large-scale systems
- distributed databases
- data engineering
- scalable architectures
