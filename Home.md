# **FlexiMove**
## **Summary**
The FlexiMove Platform is a comprehensive solution designed to facilitate the transport turnaround ("Verkehrswende") by integrating various mobility providers into a single platform.
* Users can register as providers or customers
* Providers can manage their vehicles
* Customers can make booking
* Customers can submit ratings

The application is organized as follows:

The User context mainly handles user management, such as login, registration, and updating email or addresses.

The Vehicle class manages all vehicles. The VehicleService controls their lifecycle, including registration, editing, deletion, and finding available vehicles. It also processes ratings, bookings, location data, and offers functions to query vehicles by provider as well as manage restrictions and billing models.

The PaymentProcessingService handles payment processing for bookings. It creates payment records, simulates payment statuses (completed, failed, pending), allows querying payment status, and supports deleting payments by user or booking ID.

The RatingService enables users to rate vehicles and providers, update ratings, calculate averages, and delete all ratings for a user, provider, or vehicle.

The BookingService manages vehicle bookings, including creation, trip start and end, and payment processing. It validates user data, updates vehicle status, supports payment fallback handling, and allows deleting bookings and associated payments. It also provides booking details and lists for users.

## **Functionality**
## **Functional requirements** 
### **Functional requirements for User-Context**
```
ID: Flexi-1
Name: User Account Management
Description:
A user can either be a Customer or a Provider. The permissions and available features differ based on the user's role
A Customer registers using their personal information, can search for vehicles, make bookings, and complete payments.
A Provider registers with a company name, manages their vehicle fleet, and receives ratings from customers.
Priority: High
Actors: Providers, Users
```
```
ID: Flexi-2
Name: User Account Management
Description:
A user can either be a Customer or a Provider. The permissions and available features differ based on the user's role
A Customer registers using their personal information, can search for vehicles, make bookings, and complete payments.
A Provider registers with a company name, manages their vehicle fleet, and receives ratings from customers.
Priority: High
Actors: Providers, Users
```
```
ID: Flexi-3
Name: User Data Management
Description:
Storage and management of user data such as address, password, email, phone number, and payment information.
Priority: High
Actors: User, System
```
```
ID: Flexi-4
Name: Unique Email Addresses
Description:
Ensure that each email address exists only once in the system (unique constraint).
Priority: High
Actors: System
```
```
ID: Flexi-5
Name: Dynamically Determine User Roles
Description:
Determine and assign user roles based on the concrete class implementation after loading the entity.
Priority: Medium
Actors: System
```
```
ID: Flexi-6
Name: Registration Requirement
Description:
Mark whether a user is registered to manage status.
Priority: High
Actors: User, System
```
```
ID: Flexi-7
Name: User Management
Description:
Management of user data including retrieving all users, searching by ID, and deleting users.
Priority: High
Actors: System, Administrator
```
```
ID: Flexi-8
Name: Password Change
Description:
Enable secure password changes with encryption.
Priority: High
Actors: User, System
```
```
ID: Flexi-9
Name: Email Update and Validation
Description:
Update the user’s email with validation to ensure uniqueness in the system.
Priority: High
Actors: User, System
```
```
ID: Flexi-10
Name: Update Personal Information
Description:
Modify personal information (phone number, name, driver license type, date of birth) for customers and providers.
Priority: Medium
Actors: User, System
```
```
ID: Flexi-11
Name: Update Payment and Address Information
Description:
Manage and update users’ payment and address data.
Priority: Medium
Actors: User, System
```
```
ID: Flexi-12
Name: Manage Company Data for Providers
Description:
Special management of company name data for providers.
Priority: Medium
Actors: Provider, System
```
```
ID: Flexi-13
Name: Password Verification
Description:
Validate password correctness by comparing input with the encrypted stored value.
Priority: High
Actors: User, System
```
```
ID: Flexi-14
Name: Delete Users Including Dependencies
Description:
Delete users and their dependent data such as ratings, bookings, or vehicles, depending on user type (Customer or Provider).
Priority: High
Actors: Administrator, System
```
### **Functional requirements for Vehicle-Context**
```
ID: Flexi-15
Name: Vehicle Registration
Description:
Providers can register new vehicles in the system with all relevant data (model, location, price, restrictions, etc.).
Priority: High
Actors: Provider
```
```
ID: Flexi-16
Name: Edit Vehicle
Description:
Providers can update vehicles as long as they are not booked or in use. This includes price, model, type, location, restrictions, and status.
Priority: High
Actors: Provider
```
```
ID: Flexi-17
Name: Delete Vehicle
Description:
Vehicles can be deleted if they are not in status BOOKED or IN_USE. Bookings and ratings related to the vehicle are also removed.
Priority: High
Actors: Provider, System
```
```
ID: Flexi-18
Name: Update Vehicle Status
Description:
The status of a vehicle can be updated (e.g., from AVAILABLE to IN_USE).
Priority: Medium
Actors: System, Provider
```
```
ID: Flexi-19
Name: Update Vehicle Location
Description:
The current location of a vehicle can be updated using coordinates.
Priority: Medium
Actors: System
```
```
ID: Flexi-20
Name: Show Provider Vehicles
Description:
Displays all vehicles of a specific provider, including average ratings, location address, and restrictions.
Priority: Medium
Actors: Provider
```
```
ID: Flexi-21
Name: Find Available Vehicles Nearby
Description:
Vehicles with status AVAILABLE are searched within a radius around a target coordinate, including distance calculation and display of ratings, provider name, and location.
Priority: High
Actors: User
```
```
ID: Flexi-22
Name: Retrieve Billing Model
Description:
Shows the billing model (e.g., per minute, per km) and the rate of a specific vehicle.
Priority: Medium
Actors: User, Provider
```
```
ID: Flexi-23
Name: Validate Vehicle Information
Description:
Checks during vehicle editing whether license type and age limit are correctly set depending on the vehicle type.
Priority: High
Actors: System
```
```
ID: Flexi-24
Name: External System Integration (Rating, Booking, User)
Description:
Communication with external services to manage ratings, bookings, and to query provider information.
Priority: High
Actors: System
```

### **Functional requirements for Booking-Context**

```
ID: Flexi-25
Name: Booking Management (Creation, Status, Trip)
Description:
Management of the complete booking lifecycle: creating bookings, status changes (confirmation, start, completion, cancellation), as well as recording and summarizing trip information.
Priority: High
Actors: User, System
```
```
ID: Flexi-26
Name: Booking Conversion (DTO Mapping)
Description:
Conversion of persisted booking data into transferable data objects (DTOs) for use in interfaces and frontend displays.
Priority: Medium
Actors: System
```
```
ID: Flexi-27
Name: Cost Calculation Based on Tariff Model
Description:
Calculation of trip costs after booking completion – depending on the selected tariff model: time-based or distance-based. Results are rounded commercially.
Priority: High
Actors: System
```
```
ID: Flexi-28
Name: Generate Trip Summary
Description:
Creation of a structured summary of all relevant trip data (duration, distance, cost, start/end time, locations) for completed bookings.
Priority: Medium
Actors: System
```
```
ID: Flexi-29
Name: Location Retrieval for Active or Completed Booking
Description:
Return of the last known position based on trip history or destination for applications such as vehicle tracking or user information.
Priority: Low
Actors: System

```
### **Functional requirements for Payment-Context**
```
ID: Flexi-30
Name: Payment Processing (Creation, Status Setting)
Description:
Creation of payments based on booking data, including transaction ID and status determination depending on the amount. The status is set to PENDING, COMPLETED, or FAILED.
Priority: High
Actors: System
```
```
ID: Flexi-31
Name: Payment Status Feedback
Description:
Provision of the current payment status (including amount, timestamp, transaction ID) based on the payment ID for monitoring or confirmation purposes.
Priority: Medium
Actors: User, System
```
```
ID: Flexi-32
Name: Event Publication After Payment Completion
Description:
After successful storage, an event regarding the payment status is published for further processing within the system.
Priority: Medium
Actors: System
```
```
ID: Flexi-33
Name: Deletion of User-Related Payments
Description:
Allows deletion of all payments associated with a user, e.g., during account termination or due to data privacy requirements. Includes error handling for non-existent payments.
Priority: Medium
Actors: System, Admin
```
```
ID: Flexi-34
Name: Booking-Related Payment Deletion
Description:
Deletes all payments associated with a booking – e.g., in case of cancellations or erroneous bookings. Includes error case handling.
Priority: Medium
Actors: System, Admin
```
```
ID: Flexi-35
Name: Raw Payment Creation Endpoint
Description:
Allows direct creation of a Payment entity through an unfiltered endpoint (POST /api/payments). This bypasses the standard business logic (e.g., status evaluation, transaction ID generation) and can be used for internal testing, manual insertion, or admin utilities.
Priority: Low
Actors: Developer, Admin
```
```
ID: Flexi-36
Name: Raw Payment Fetch Endpoint
Description:
Provides direct access to a Payment entity by ID via GET /api/payments/{paymentId} without business logic or DTO mapping. Useful for debugging or internal inspection of the complete payment structure.
Priority: Low
Actors: Developer, Admin
```
### **Functional requirements for Rating-Context**
```
ID: Flexi-37
Name: Vehicle Rating
Description:
Allows users to rate vehicles. Existing ratings by a user for a vehicle can be updated.
Priority: High
Actors: User, System
```
```
ID: Flexi-38
Name: Provider Rating
Description:
Allows users to rate providers. Existing ratings by a user for a provider can be updated.
Priority: High
Actors: User, System
```
```
ID: Flexi-39
Name: Retrieve Average Vehicle Rating
Description:
Returns the average rating of a vehicle. If no rating exists, 0 is returned.
Priority: Medium
Actors: System, User
```
```
ID: Flexi-40
Name: Retrieve Average Provider Rating
Description:
Returns the average rating of a provider. If no rating exists, 0 is returned.
Priority: Medium
Actors: System, User
```
```
ID: Flexi-41
Name: Delete All Ratings by User
Description:
Deletes all ratings made by a user for vehicles and providers, e.g., during account deletion.
Priority: Medium
Actors: System, Admin
```
```
ID: Flexi-42
Name: Delete All Ratings of a Provider
Description:
Deletes all ratings associated with a specific provider.
Priority: Medium
Actors: System, Admin
```
```
ID: Flexi-43
Name: Delete All Ratings of a Vehicle
Description:
Deletes all ratings associated with a specific vehicle.
Priority: Medium
Actors: System, Admin
```
* Link to our Trello Board with further requirements: https://trello.com/b/mUwHjjVq/fleximove

### Event-storming session
To better understand the functional workflows and domain logic of our system, we conducted an event-storming session — a collaborative modeling technique originally introduced by Alberto Brandolini. The goal was to explore the domain through the lens of domain events, actions and interactions in a highly visual and interactive format.
We used the online whiteboarding platform Miro (https://miro.com/) to document the session digitally:
[![Event-Storming](https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Event-storming.jpg)](https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Event-storming.jpg)

* Click the image to open a full-size version in a new tab

**## Description of the domain concepts (domain model)**
Description of the domain concepts in the form of one or more DDD models and textual explanation (*Lab Assignment 2, Task 2.2; Lab Assignment 3; Lab Assignment 4*)

![Domain model](![image](https://www.plantuml.com/plantuml/png/fLNDRXCn4BxlK_X64UeB8AXQ6eGgjQZg3tVZdMv6MTihpspQ2l7ksElPoDOgJO0Sal7yVpEVdNDY7NYqVVDEVTxtYRP7Wg1kjDCTM72iBhrZUE4teqolYNBahqR5p-FZrKfXEybVtMZLDHfm19FYdWEwJetHtMbRwS1gx4l541C_-v0pIHBL5ya-1EYG6CB9-tpM8w_1CHhDCEl6eOsds-2Vi4_Atusq75LRR1Tj5msK7POD_LVnvi0EVi0QJG__jWO9Na0IUH38LradtW-l0oYENwNodZMFf6ZwcGpVm5_x20wzKxq8PSGT40SqIKqg58TY59As7i-SjLnEsThX_OZtfMReV7XLHeJIkGKo0OTKg2opR7rPRZM63DlgbrN0RKptW59wXSJQ6KWsaRC17IkBxg8hZlhb5WBjHcBMO3QNtWuzfh2JT2lY30unv8ltcuJeU5f8n3vQfBfNnNcRfoAgbMP8S1CN0YUfLeDhHLbn9BlFfuKrHbKsQN59knll86xK4-UXJMbd0iKiisZI2FkIGmy1XtsGV-Po0l4QYJyLtPtj24xrabiHQbgq8iplWl5X1-vapdJ4Oc_rwr_UTuau2gLCKbi_kZnBYQvcNk-MurVKso536u8tGBlh6-1fZ0iu0jbtp_Y4ilhZuPLXnvAtnbncgDyvUHOi4EaEQjW4ZY_oZ6Aw7hHJI7UWMw5WGJkhm-OYsMGE1mPn1ttcrHe7UjDt-aSzFJtRNTwFokeDK9F_jyGe3rWq-cT7ZHnBKq8TpMjDILfwrAzVzYmrZTIloqrZhctfkaL31mw2PgYDGhNAFYEibXGz0XZ0RPbWwSC1kmu2DUVWsj7sVm00)chments/assets/ba435a1e-5865-44ee-96ed-d08c2bca5451)

![Domain model](https://www.plantuml.com/plantuml/png/fLNDRXCn4BxlK_X64UeB8AXQ6eGgjQZg3tVZdMv6MTihpspQ2l7ksElPoDOgJO0Sal7yVpEVdNDY7NYqVVDEVTxtYRP7Wg1kjDCTM72iBhrZUE4teqolYNBahqR5p-FZrKfXEybVtMZLDHfm19FYdWEwJetHtMbRwS1gx4l541C_-v0pIHBL5ya-1EYG6CB9-tpM8w_1CHhDCEl6eOsds-2Vi4_Atusq75LRR1Tj5msK7POD_LVnvi0EVi0QJG__jWO9Na0IUH38LradtW-l0oYENwNodZMFf6ZwcGpVm5_x20wzKxq8PSGT40SqIKqg58TY59As7i-SjLnEsThX_OZtfMReV7XLHeJIkGKo0OTKg2opR7rPRZM63DlgbrN0RKptW59wXSJQ6KWsaRC17IkBxg8hZlhb5WBjHcBMO3QNtWuzfh2JT2lY30unv8ltcuJeU5f8n3vQfBfNnNcRfoAgbMP8S1CN0YUfLeDhHLbn9BlFfuKrHbKsQN59knll86xK4-UXJMbd0iKiisZI2FkIGmy1XtsGV-Po0l4QYJyLtPtj24xrabiHQbgq8iplWl5X1-vapdJ4Oc_rwr_UTuau2gLCKbi_kZnBYQvcNk-MurVKso536u8tGBlh6-1fZ0iu0jbtp_Y4ilhZuPLXnvAtnbncgDyvUHOi4EaEQjW4ZY_oZ6Aw7hHJI7UWMw5WGJkhm-OYsMGE1mPn1ttcrHe7UjDt-aSzFJtRNTwFokeDK9F_jyGe3rWq-cT7ZHnBKq8TpMjDILfwrAzVzYmrZTIloqrZhctfkaL31mw2PgYDGhNAFYEibXGz0XZ0RPbWwSC1kmu2DUVWsj7sVm00)

TODO Domain Model:
- Add Rating
- Add BankAccount to the User
- Add other attributes to the provider and user (email, phone number, address)
- Add Location class with the longitude and latitude for User and Vehicle (Location will not have its own id and database table)
- Change GeoLocation to location class in the Booking (startLocation will be the current location of a user)
- Remove the list of locations from the Trip class
- Add ident number attribute to the vehicle (ident number's purpose is a unique identification number of e.g. a car)
- Vehicle Type is an Enum, so remove all attributes from it
- Remove ID from VehicleRestrictions class (it will not have its own table in the database) and add a License enum to it
- Add BillingModel enum to the Vehicle class
- Add Price to the Vehicle entity (Price class consists of an "amount"-attribute and BillingModel Enum)
- Remove Money cost from the Booking entity
- Rename Money amount as "totalAmount" in the Payment entity

Bounded Context with Context Mapping
<img width="667" alt="Снимок экрана 2025-05-01 в 15 31 58" src="https://github.com/user-attachments/assets/d76e7874-3e49-44be-aaf2-db3f10b1b487" />
* Admin (administration of users, vehicles, bookings, payments, and ratings information) and Notification (sending notifications e.g., booking confirmations, user has successfully registered confirmations) functionalities are optional, but Notification will be implemented inside of the User Management and Booking Context.

| Context | Responsibility |
|---------|----------------|
| **User Management Context** | Registration, login and user management |
| **Vehicle Management Context** | Managing vehicles and monitoring their status |
| **Booking Management Context** | Booking vehicles and managing booking history |
| **Payment Management Context** | Processing payments for bookings |
| **Rating Management Context** | Rating vehicles and providers |


Tactical Design of the User Management Bounded Context
![TactialDesign-2025-04-27-1555](https://github.com/user-attachments/assets/9bb31150-cf61-422e-b671-a935c44bb53c)

Tactical Design of the Vehicle Management Bounded Context
![Vehicle_Context_Tactical_Design](https://github.com/user-attachments/assets/afe775fa-e264-497c-8a84-988f7bc056d8)

Tactical Design of the Booking Management Bounded Context
![Booking_Context_Tactical_Design](https://www.plantuml.com/plantuml/png/hLL1R-8w4BxpAomkRTzxyBfNL4MbaAxGGbi1sxknXyHRnuxi2IrRzR-l4nmthgZAOGyeusy-ZsU-6PjhYzHWLSYUVHAgf8OMvBL7I4uLVpO24HJPKcd1OJQdN3yBbGMaq4gptEW229ggHgHGWFiIY3QOQmSmIQqT8ngngH1cJAkL-0tailVMwvMKFT4CIFz6wwSwxe8gjov08PbeXV22_IQRCxSqGAQwe4AHXUOWsz2atNjrDSuo0nb5M6gDITBi96H0DWV6Z8ySsPlULLamDVxJVGEuWrmm2JN-s9hUPP5YPKESLRFqFXG5t3hzO4JMhUbTJ5iSkRmLx1laNy8CK0GVvlp2eqqpraQK0G75epMZYe7ixdjplo16pNLAf0e5xZiIeCDTFOq_56DqXIxPkR1uzHtqN3EAGgl4kxd3tMcECVLMwwXCGtGER_da331jU1kdczqPUQIo0dA_-GKCBJcteYYbs0hW5o7vq1nNGKC_i9CaC8Akdp8QZOzuGLL5tBLQ9WS6aIRBTBnEf_-HoVtTxMovgCtLUhpqsE9XdXxCyTqadS_JQRSwFvahC3l1m3fCA0IpfGpQKn-COExZAUGrD5IoIhxFmaHRZ9NpiTCTABGVnPeqSyGRfwlem6rMIH9DXIlQd4ISQDSP-8eQpc_cKNx6zYMCIzViPYg2HXy3TIX1ehzxLpoQ0Nfe2aY5jB7QIoYr5QZD_bWJtxqXkwrG_6O_u_w05ZYyA06qT0TXKPMS8iJdfYy8Hb7PwXFVaIWN_oXvOkHweFi25BOk7_i7x5rTiX7NvgAq3lK5aVwtFlbdC23zo-7GcRM07UzmcCItvhXlncFy_QB6U7W2E_1Wa1mRvX4fguqKDWSRayCqdyJqu_mrDvxde_GU-NnOkp56VcBj_uNcTV_iAJlZyHgHofw-BtvRJjmRZv5BMcl3XQeJ9yy2yoy3nCCs8cX4be6nxg_z6XIl2la7)

Tacttical Design of the Payment Service Bounded Context
![hLRRRk8m47tFLupwr5N43qG8jToggAL1GFTrPPnfyEBOMTkXYrRxx-kG2mw4GgNb0TapFcUEPyQZF6X3bCbJ3dEoJr6O6H4amM8raiBWR-FfBHCPKII5L0f9Dqgc24Rbw7ZqXiJoWua4tWdNheSpWMQV8KXbDj8pp72iOy4n6DJHl8pGhJN2tUL3T_37ym0e9rhNN8LBISvHMIVOdvyfIL7hgTKxbD8AIkuL_ifHcw06BShz](https://github.com/user-attachments/assets/d21530e4-c825-4803-8014-27a678807c69)

Tactical Design of the Rating Service Bounded Context
[![Rating Context Tactical Design](https://github.com/user-attachments/assets/a1dc4d9f-cd75-4c77-8666-d4850502ebeb)](https://github.com/user-attachments/assets/a1dc4d9f-cd75-4c77-8666-d4850502ebeb)



**## Architecture design**
Describe the design of your architecture here, e.g. using UML models (class diagrams of the domain concepts, component diagrams of the microservice artifacts, deployment diagrams, etc.) and textual explanations. 


## **Technologies**

    - Spring Boot
    - Spring Cloud
    - Maven: dependency management

- User Service

The UserService is a Spring-based service that provides the core business logic for managing users in a carsharing or booking system. It supports two user roles:

* * Customer (end user)

* * Provider (vehicle provider)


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

- Rating Service

     - Framework: Spring Boot  
     - API layer: `RatingController` (REST endpoints for provider/vehicle ratings and averages)  
     - Domain logic: `RatingService` (handles scoring and averaging)  
     - Persistence: Spring Data JPA + H2 in-memory database  
     - Discovery: Eureka client  
     - Errors: GlobalExceptionHandler for handling not-found and generic exceptions

## **LEMMA**
The Language Ecosystem for Modeling Microservice Architecture (LEMMA) was used for the model-driven development of the FlexiMove system. LEMMA is a framework for the domain-specific modeling of microservices and supports the structured separation of functional and technical aspects of a system. The aim is both to precisely describe the technical complexity of a domain and to create a basis for automated code generation and microservice architecture documentation.

## Modeling the FlexiMove domains with LEMMA
The FlexiMove system consists of several microservices, including Booking, Payment, Rating, User and Vehicle. The domain models were modeled using LEMMA and structured in separate contexts for each microservice. Central concepts of domain-driven design (DDD) such as entities, value objects, enumerations, aggregates and domain services (procedures) were used.

### Booking Service:
The booking logic was modeled as a booking entity with a large number of value objects (e.g. GeoLocation, TimeFrame, Trip). The booking status (BookingStatus) and relevant domain operations (e.g. confirm(), startTrip(), endTrip()) were explicitly defined via procedures and enums. This clearly structures the lifecycle management of bookings.

### Payment Service:
Payment processing is based on the payment entity, which encapsulates central values such as amount, currency, billingModel and paymentStatus. Value objects were also used here for clear typing and structuring (e.g. PaymentId, Amount).

### Rating Service:
Both vehicle and provider ratings were modeled as separate entities (RatingVehicle, RatingProvider). Ratings each consist of a score (value object) as well as comments and metadata (e.g. timestamp, user ID). The separation of the rating types facilitates future extensions and service coupling.

### User Service:
The User Service uses an inheritance-based model in which the Customer and Provider extend the common User entity. Value objects such as Email, Password, Address and PaymentInfo ensure secure, consistent modeling. Different user roles were modeled using enums such as DriverLicenseType.

### Vehicle Service:
The Vehicle entity maps central properties of a vehicle, such as identificationNumber, vehicleType, status, price and location information as well as usage restrictions.
The business logic was mapped using the following value objects:
* IdentificationNumber (for unique identification),
* Location (geocoordinates),
* Price (consisting of amount and BillingModel) and
* VehicleRestrictions (e.g. age restriction, driver's license type)
