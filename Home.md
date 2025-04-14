# **FlexiMove**

## **Summary**
The FlexiMove Platform is a comprehensive solution designed to facilitate the transport turnaround ("Verkehrswende") by integrating various mobility providers into a single platform. Users can search for, book, and pay for different types of vehicles (e-scooters, bicycles, e-bikes, e-cars) based on their current location, while providers can manage their vehicle fleets and track usage. The platform implements a microservice architecture with domain-driven design principles using Spring Boot, Spring Cloud, PostgreSQL with PostGIS extension, Redis, Kafka, Docker, and Kubernetes. Maven will be used to manage dependencies and to build project.

## **Functionality**
### Functional requirements (Lab Assignment 2, Task 2.1)
```
ID: Flexi-1
Name: User Account Management
Description:
The platform must be able to manage user accounts for both providers and regular users. Registration, login, and access permissions are based on the user's role.
Priority: High
Actors: Providers, Users
```
```
ID: Flexi-2
Name: Vehicle Management by Providers
Description:
Providers must be able to create, view, edit, and delete vehicles on the platform. The platform should support full CRUD operations for vehicles.
Priority: High
Actors: Providers
```
```
ID: Flexi-3
Name: Vehicle Type Support
Description:
Providers should be able to offer vehicles of various types, such as e-scooters, bicycles, e-bikes, and e-cars. The vehicle type is selected during creation and influences how the vehicle is displayed and managed.
Priority: High
Actors: Providers
```
```
ID: Flexi-4
Name: Pricing and Billing Model Definition
Description:
Providers must be able to define the price and the billing model for each vehicle. Supported models may include billing per hour or per kilometer. This information is displayed to users during booking.
Priority: High
Actors: Providers
```
```
ID: Flexi-5
Name: Vehicle Usage Restrictions
Description:
Providers should be able to define usage restrictions for their vehicles, such as maximum driving time, maximum kilometers per booking, age restrictions, or the maximum number of passengers. These restrictions must be validated during the booking process.
Priority: High
Actors: Providers
```
```
ID: Flexi-6
Name: Fleet Status Overview
Description:
Providers must be able to access the current status of their fleet. This includes whether a vehicle is available or currently booked, the last known location + optional battery status (for electric vehicles) and maintenance or error reports.
Priority: High
```
```
ID: Flexi-7
Name: Vehicle Search Based on User Location
Description:
Users must be able to search for currently available vehicles near their current location. The platform should return real-time results based on GPS or manually selected position.
Priority: High
Actors: Users
```
```
ID: Flexi-8
Name: Filter Vehicles in Search
Description:
Users should be able to filter available vehicles by type (e.g., e-scooter, e-bike) and by restriction criteria (e.g., max distance, age restriction). This enables personalized and efficient vehicle selection.
Priority: Medium
Actors: Users
```
```
ID: Flexi-9
Name: Book Vehicle for Immediate Use
Description:
Users must be able to book an available vehicle directly via the platform for immediate usage. The booking should include vehicle details, start time, and current location.
Priority: High
Actors: Users
```
```
ID: Flexi-10
Name: End Vehicle Usage
Description:
Users must be able to terminate the usage of a vehicle via the platform. Upon termination, the system should calculate the usage time or distance and prepare the final booking status.
Priority: High
Actors: Users
```
```
ID: Flexi-11
Name: Process Payment
Description:
Users must be able to pay for vehicle usage directly through the platform. The payment process should support common digital methods (e.g., credit card, PayPal) and reflect the correct billing model.
Priority: High
Actors: Users
```
```
ID: Flexi-12
Name: Rate Vehicles and Providers
Description:
After using a vehicle, users should be able to rate the vehicle and the provider. The ratings help maintain quality and transparency across the platform.
Priority: Medium
Actors: Users
```
```
ID: Flexi-13
Name: View Booking History
Description:
Users should be able to view their previous bookings. The history should include date, vehicle used, provider, duration, and total cost.
Priority: Medium
Actors: Users
```

**## Description of the domain concepts (domain model)**
Description of the domain concepts in the form of one or more DDD models and textual explanation (*Lab Assignment 2, Task 2.2; Lab Assignment 3; Lab Assignment 4*)

![Domain model](https://github.com/user-attachments/assets/ba435a1e-5865-44ee-96ed-d08c2bca5451)

**## Architecture design**
Describe the design of your architecture here, e.g. using UML models (class diagrams of the domain concepts, component diagrams of the microservice artifacts, deployment diagrams, etc.) and textual explanations. 


## **Technologies**

    - Spring Boot : 
    - Spring Cloud : 
    - PostgreSQL :  
    - PostGIS : 
    - Redis : cache
    - Kafka : 
    - Docker : containerization
    - Kubernetes : container orchestrization
    - Maven: dependency management


## **Solution architecture**


- User Service

    - Implemented with Spring Boot and Spring Security
    - Stores user data in MongoDB
    - Exposes REST APIs for user registration, authentication, and profile management
    - Uses JWT for stateless authentication


- Provider Service

    - Implemented with Spring Boot
    - Stores provider data in MongoDB
    - Exposes REST APIs for provider registration, profile management, and fleet analytics
    - Implements role-based access control for provider operations

- Vehicle Service

    - Implemented with Spring Boot
    - Stores vehicle data in PostgreSQL with PostGIS extension
    - Publishes vehicle status updates to Kafka
    - Implements CRUD operations for vehicle management

- Search Service

     - Implements geospatial search using PostGIS
     - Caches frequently accessed location data in Redis
     - Subscribes to Kafka for real-time vehicle status updates
     - Provides filtering capabilities based on vehicle type and restrictions

- Booking Service

     - Manages the booking lifecycle
     - Stores booking data in PostgreSQL
     - Publishes booking events to Kafka
     - Implements transactional boundaries for booking operations

- Payment Service

     - Integrates with payment gateways
     - Implements different billing models
     - Ensures PCI compliance for payment processing
     - Publishes payment events to Kafka

