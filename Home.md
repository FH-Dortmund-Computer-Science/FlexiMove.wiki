# **FlexiMove**
## **Summary**
The FlexiMove Platform is a comprehensive solution designed to facilitate the transport turnaround ("Verkehrswende") by integrating various mobility providers into a single platform.
* * Users can register as providers or customers
* * Providers can manage their vehicles
* * Customers can make booking
* * Customers can submit ratings.
The application is organized as follows:
The User context mainly handles user management, such as login, registration, and updating email or addresses.

The Vehicle class manages all vehicles. The VehicleService controls their lifecycle, including registration, editing, deletion, and finding available vehicles. It also processes ratings, bookings, location data, and offers functions to query vehicles by provider as well as manage restrictions and billing models.

The PaymentProcessingService handles payment processing for bookings. It creates payment records, simulates payment statuses (completed, failed, pending), allows querying payment status, and supports deleting payments by user or booking ID.

The RatingService enables users to rate vehicles and providers, update ratings, calculate averages, and delete all ratings for a user, provider, or vehicle.

The BookingService manages vehicle bookings, including creation, trip start and end, and payment processing. It validates user data, updates vehicle status, supports payment fallback handling, and allows deleting bookings and associated payments. It also provides booking details and lists for users.

## **Functionality**
### Functional requirements (Lab Assignment 2, Task 2.1)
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
