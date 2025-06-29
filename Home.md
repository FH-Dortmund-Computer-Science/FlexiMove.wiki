# **FlexiMove**
## **Summary**
The FlexiMove Platform is a comprehensive solution designed to facilitate the transport turnaround ("Verkehrswende") by integrating various mobility providers into a single platform.
* Users can register as providers or customers
* Providers can manage their vehicles
* Customers can make booking
* Customers can submit ratings

The application is organized as follows:

**User Service** handles user-related functionality such as registration, login, and updating personal information (e.g., email and address).

**Vehicle Service** manages all vehicle-related data. The VehicleService oversees the vehicle lifecycle, including registration, editing, deletion, availability checks, and restrictions. It also manages vehicle ratings, bookings, location tracking, and billing models. Providers can query and manage their own vehicles.

**BookingService** manages the complete booking process, including booking creation, trip start and end, cost calculation, and payment processing. It validates user eligibility (e.g., age and license), updates vehicle availability, handles fallback scenarios for failed payments, and supports deletion of bookings and associated payments. The service also provides detailed booking views and booking history per user.

**Payment Service** handles the creation and management of payments for bookings. It simulates payment statuses (e.g., completed, failed, pending), supports querying payment details, and allows deletion of payment records by user or booking ID.

**Rating Service** enables users to submit and update ratings for both vehicles and providers. It calculates average ratings and supports bulk deletion of ratings based on user, provider, or vehicle.

## Functionality
### Functional requirements 
#### **Functional requirements for User-Context**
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
Name: Unique Email Addresses
Description:
Ensure that each email address exists only once in the system (unique constraint).
Priority: High
Actors: System
```
```
ID: Flexi-4
Name: Dynamically Determine User Roles
Description:
Determine and assign user roles based on the concrete class implementation after loading the entity.
Priority: Medium
Actors: System
```
```
ID: Flexi-5
Name: Registration Requirement
Description:
Mark whether a user is registered to manage status.
Priority: High
Actors: User, System
```
```
ID: Flexi-6
Name: User Management
Description:
Management of user data including retrieving all users, searching by ID, and deleting users.
Priority: High
Actors: System
```
```
ID: Flexi-7
Name: Password Change
Description:
Enable secure password changes with encryption.
Priority: High
Actors: User, System
```
```
ID: Flexi-8
Name: Email Update and Validation
Description:
Update the user’s email with validation to ensure uniqueness in the system.
Priority: High
Actors: User, System
```
```
ID: Flexi-9
Name: Update Personal Information
Description:
Modify personal information (phone number, name, driver license type, date of birth) for customers and providers.
Priority: Medium
Actors: User, System
```
```
ID: Flexi-10
Name: Update Payment and Address Information
Description:
Manage and update users’ payment and address data.
Priority: Medium
Actors: User, System
```
```
ID: Flexi-11
Name: Manage Company Data for Providers
Description:
Special management of company name data for providers.
Priority: Medium
Actors: Provider, System
```
```
ID: Flexi-12
Name: Password Verification
Description:
Validate password correctness by comparing input with the encrypted stored value.
Priority: High
Actors: User, System
```
```
ID: Flexi-13
Name: Delete Users Including Dependencies
Description:
Delete users and their dependent data such as ratings, bookings, or vehicles, depending on user type (Customer or Provider).
Priority: High
Actors: System
```
#### **Functional requirements for Vehicle-Context**
```
ID: Flexi-14
Name: Vehicle Registration
Description:
Providers can register new vehicles in the system with all relevant data (model, location, price, restrictions, etc.).
Priority: High
Actors: Provider
```
```
ID: Flexi-15
Name: Edit Vehicle
Description:
Providers can update vehicles as long as they are not booked or in use. This includes price, model, type, location, restrictions, and status.
Priority: High
Actors: Provider
```
```
ID: Flexi-16
Name: Delete Vehicle
Description:
Vehicles can be deleted as long as they are not booked or in use. Bookings, ratings and payment information related to the vehicle are also removed.
Priority: High
Actors: Provider, System
```
```
ID: Flexi-17
Name: Update Vehicle Status
Description:
The status of a vehicle can be updated (e.g., from AVAILABLE to RETIRED).
Priority: Medium
Actors: System, Provider
```
```
ID: Flexi-18
Name: Update Vehicle Location
Description:
The current location of a vehicle can be updated using coordinates.
Priority: Medium
Actors: System
```
```
ID: Flexi-19
Name: Show Provider Vehicles
Description:
Displays all vehicles of a specific provider, including average ratings, location address, and restrictions.
Priority: Medium
Actors: Provider
```
```
ID: Flexi-20
Name: Find Available Vehicles Nearby
Description:
Vehicles with status AVAILABLE are searched within a radius around a target coordinate, including distance calculation and display of ratings, provider name, and location.
Priority: High
Actors: User
```
```
ID: Flexi-21
Name: Retrieve Billing Model
Description:
Shows the billing model (e.g., per minute, per km) and the rate of a specific vehicle.
Priority: Medium
Actors: User, Provider
```
```
ID: Flexi-22
Name: Validate Vehicle Information
Description:
Checks during vehicle editing whether license type and age limit are correctly set depending on the vehicle type.
Priority: High
Actors: System
```
```
ID: Flexi-23
Name: Filter Vehicles in Search
Description:
Users should be able to filter available vehicles by type (e.g., e-scooter, e-bike) and by restriction criteria (e.g., max distance, age restriction). This enables personalized and efficient vehicle selection.
Priority: Medium
Actors: User
```

#### **Functional requirements for Booking-Context**
```
ID: Flexi-24
Name: Booking Management (Creation, Status, Trip)
Description:
Management of the complete booking lifecycle: creating bookings, status changes (confirmation, start, completion, cancellation), as well as recording and summarizing trip information.
Priority: High
Actors: User, System
```
```
ID: Flexi-25
Name: Cost Calculation Based on Tariff Model
Description:
Calculation of trip costs after booking completion depending on the selected tariff model: time-based or distance-based.
Priority: High
Actors: System
```
```
ID: Flexi-26
Name: Generate Trip Summary
Description:
Creation of a structured summary of all relevant trip data (duration, distance, cost, start/end time, locations) for completed bookings.
Priority: Medium
Actors: System
```
```
ID: Flexi-27
Name: Location Retrieval for Active or Completed Booking
Description:
Return of the last known position based on trip history or destination for applications such as vehicle tracking or user information.
Priority: Low
Actors: System
```
```
ID: Flexi-28
Name: View Booking History
Description:
Users should be able to view their previous bookings. The history should include date, vehicle used, provider, duration, and total cost.
Priority: Medium
Actors: Users
```
#### **Functional requirements for Payment-Context**
```
ID: Flexi-29
Name: Payment Processing (Creation, Status Setting)
Description:
Creation of payments based on booking data, including transaction ID and status determination depending on the amount.
Priority: High
Actors: System
```
```
ID: Flexi-30
Name: Payment Status Feedback
Description:
Provision of the current payment status (including amount, timestamp, transaction ID) based on the payment ID for monitoring or confirmation purposes.
Priority: Medium
Actors: User, System
```
```
ID: Flexi-31
Name: Deletion of User-Related Payments
Description:
There must be a possibility to allow deletion of all payments associated with a user, e.g., during account termination or due to data privacy requirements. Includes error handling for non-existent payments.
Priority: Medium
Actors: System
```
```
ID: Flexi-32
Name: Booking-Related Payment Deletion
Description:
There must be a possibility to delete all payments associated with a booking, e.g. in case of cancellations or erroneous bookings.
Priority: Medium
Actors: System
```
#### **Functional requirements for Rating-Context**
```
ID: Flexi-33
Name: Vehicle Rating
Description:
There must be a possibility to allow users to rate vehicles.
Priority: High
Actors: User, System
```
```
ID: Flexi-34
Name: Provider Rating
Description:
There must be a possibility to allow users to rate providers.
Priority: High
Actors: User, System
```
```
ID: Flexi-35
Name: Retrieve Average Vehicle Rating
Description:
There must be a possibility to return the average rating of a vehicle.
Priority: Medium
Actors: System, User
```
```
ID: Flexi-36
Name: Retrieve Average Provider Rating
Description:
There must be a possibility to return the average rating of a provider.
Priority: Medium
Actors: System, User
```
```
ID: Flexi-37
Name: Delete All Ratings by User
Description:
There must be a possibility to delete all ratings made by a user for vehicles and providers, e.g., during account deletion.
Priority: Medium
Actors: System
```
```
ID: Flexi-38
Name: Delete All Ratings of a Provider
Description:
There must be a possibility to delete all ratings associated with a specific provider.
Priority: Medium
Actors: System
```
```
ID: Flexi-39
Name: Delete All Ratings of a Vehicle
Description:
There must be a possibility to delete all ratings associated with a specific vehicle.
Priority: Medium
Actors: System
```
* Link to our Trello Board with further requirements: https://trello.com/b/mUwHjjVq/fleximove

### Domain Description (*Lab Assignment 2, Task 2.2; Lab Assignment 3; Lab Assignment 4*)
#### Event-storming session
To better understand the functional workflows and domain logic of our system, we conducted an event-storming session - a collaborative modeling technique originally introduced by Alberto Brandolini. The goal was to explore the domain through the lens of domain events, actions and interactions in a highly visual and interactive format.
We used the online whiteboarding platform Miro (https://miro.com/) to document the session digitally:
[![Event-Storming](https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Event-storming.jpg)](https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Event-storming.jpg)

* Click the image to open a full-size version in a new tab

#### Domain Model
![Domain model](https://www.plantuml.com/plantuml/png/fLHBJzmm4BxdLun0Qa45bVCALYo1bP3AGx3GNeqpBDOcTcHFg6Yr_xsEaucCIz93EItp_XxEgIDXgQdAp6sKheKL5SXIEBSWikgf8RoKHj-hNmX76PaQoC2J8J8L5CgY96Lqbds6avCJEBjvk3w_E8VyvdfryMCrWyi2DIbwWq-maD8qcbnRcDL2RiGQOUV1eVN9MsjULU5_NWdjuvNlse7V6NINGAWwFeQznS7kSfddHqVxC9-70e0lO76j7A7Ts-y3eg6NTh4KX4EmgGl_hz_qhCekkiru0n_m_rkg061P8bAyWr5S5c73uy5kdY_zNxiXEMAaA8EEXiF3UJyf0-u8qQWzsuug4YwBQ7ulnoE-A5dYY0oS7UV8LwcrJYY_9q6DIuBVZ1IjTPYaPCVghSO9fivKMIgzlZ85bkDbFAmxuDzrT-Z8gk3ej3e6gLnkghfKGjDtHIzxZKFBA7XK42J2acG-M9XKn0ZJvXXLQW8kd87vwL7C9wnmPip6htZlW3uOoSvr4xA7JyWWCEfY-2s5bbYc8g-igfdWnQAbE7bfqjXYp24hLU6TqEifVt3ln--80Nc-mYbfY1SayM7eh0FyrGEDdoKN-tmbDkZ9JpKTyihrJmMBIObknLk5VtqqEHg9n9KJ8jNMI7HkaCRYSzChjUrEo8tMA6cuamoFpM8UUDKCrgZH2WfGno3S2VAD2O8-60FmeMcJjOlOwWmY17kAUoJ9m7jfx9HJSbCDlAL6uPiyw7ZQkmGFY7p0MS-FUkri43Sm1fY5wzCyEoPARxDJr4LJbNy0)


#### Bounded Context with Context Mapping
<img width="597" alt="realised" src="https://github.com/user-attachments/assets/dea05460-a994-48f7-898c-3f3ea7e43172" />

> **Note:**  
> This context map illustrates the current relationships between bounded contexts in the application.  
> In several cases, the pattern used is *Conformist*, meaning the downstream service adopts the data model and API of the upstream service without translation or isolation.  
> While this can simplify short-term integration, it introduces tight coupling and increases the risk of breakage when upstream services evolve.  
> In a real-world, production-grade system, it is recommended to implement an **Anticorruption Layer (ACL)** in places for example like **Booking**-**Payment**-connection.


| Context | Responsibility |
|---------|----------------|
| **User Management Context** | Registration, login and user management |
| **Vehicle Management Context** | Managing vehicles and monitoring their status |
| **Booking Management Context** | Booking vehicles and managing booking history |
| **Payment Management Context** | Processing payments for bookings |
| **Rating Management Context** | Rating vehicles and providers |


#### Tactical Design of the User Management Bounded Context
![TactialDesign-2025-04-27-1555](https://github.com/user-attachments/assets/9bb31150-cf61-422e-b671-a935c44bb53c)

#### Tactical Design of the Vehicle Management Bounded Context
![Vehicle_Context_Tactical_Design](https://github.com/user-attachments/assets/afe775fa-e264-497c-8a84-988f7bc056d8)

#### Tactical Design of the Booking Management Bounded Context
![Booking_Context_Tactical_Design](https://www.plantuml.com/plantuml/png/jLDDRnen4BtpAqPSahI5fbSKeH0W5Iea4T3S7NjOt7ZjbJsRP5lblzTUl2wxIfjJ9T2EtnlFnvlnfIDcgSnLpprANJ3BSlZL0zWpBPwj948DEwOSUipjcJ3FKcS9oOqsV6zDZa2s38YI6gag48oblV40Lyov2P6L3oNXWXkzaJyHpdkllLx1-2FB4FfNnZo6k2kc_Jb7JJ0rcl25-dKr9_ve4MOcPrB3oWXKJMXexbvSJBBCOiO8ryRGU5pV11Z0my5Z8KRUEPgHAXtQW7_ttmG-uLvoXG6_ZsP3EM9KkXHdKnyZHpB7QwyVZc3Rc97Ynj78rwsngf6Fm2qomXZcz2oYzJ2sLXO9GIrQPyuqHzMzLrZ3qRaxLWNjQlZL_vD68OGNQAv9KdMa37ayj1durACr9VaUbjBHnLSqIyCPIQF7aHOU3qMCO1QjXYXjxUY9Q4NYIYeLHDSx4-kro8qLJUJZUa_WdgaIuVRX1t9oSEfaNYYvaoZEkYDV2DzJxNxm7e-JHnh0NpsEYdh31tMPjuSSvFDW4c-wda-syzadcDxUN2_Mgs1kjfDrn5Pto_d1dDnCvyjbCEycYrdJQTtgfF2j7JI03TedoR7Ruv5BzF3v_ySAPKWHcY4ngLnxAciiZ9DaREMFKXFQ7UFOLFc7JTNjf1PNrK8q2I9mU6W9TEm9qw4i12Divvs_45hDLADFUoDQjSIt6XrRL7mO3HLZVyFAzwLgSTrU5iwZiI7eV-d3Xy40-kV3eJU3W4ViS3XkRyVRt49qyBIMRRppGkhVFnPWC4WPHd4BtEVSYA29U_zcTsGZADtxzpho-iJ6M25rI0xFalRl1cWFOGHaPPQXTRtNtYLgKURgDm00)

#### Tactical Design of the Payment Service Bounded Context
![Screenshot 2025-06-29 at 7 39 00 PM](https://github.com/user-attachments/assets/c3049022-c1dd-4506-84cb-55b7efc323fe)


#### Tactical Design of the Rating Service Bounded Context
![Tactical Design Edited](https://github.com/user-attachments/assets/e81df734-e208-48d9-b524-28f76a879882)


### Frontend overview
This section provides a structured overview of the FlexiMove frontend, which was built with Angular, highlighting the two distinct perspectives:
* Private customers, who use the app to search, book and manage their vehicle bookings
* Business providers, who use the app to monitor and manage their fleet

#### Customer Interface
**Key Features:**

* Vehicle Search & Discovery
  * Customers can search for nearby available vehicles by entering an address (manually or using their current location) and a search radius. The results are shown on a map and in a detailed list. Vehicles can be sorted (e.g., by price, distance, ratings) and filtered based on type, license requirements, booking duration and more. 
> **Note:** 
> Vehicle Search is using the Geocoding API https://geocode.maps.co internally, so sometimes it can come to the "Error fetching vehicles"-failure because of the limited use of the corresponding API.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/customer-page.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/customer-page.png" width="45%" />
  </a>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/customer-vehicle-result.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/customer-vehicle-result.png" width="45%" />
  </a>
</p>

* Booking Functionality
  * When booking a vehicle, the app automatically checks if the user meets the vehicle's age and license requirements. Bookings are confirmed and shown in the “My Bookings” section.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Book-Vehicle.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Book-Vehicle.png" width="700px" />
  </a>
</p>

* Booking Management
  * Customers can view all their bookings and perform actions such as cancel booking, start trip, end trip or pay—depending on the booking status. Completed, paid and cancelled trips allow submitting optional ratings for the vehicle and provider.
> **Note:** 
> A booking can be cancelled only if it's confirmed and has not been started yet.
> Each booking includes information about both the pickup and drop-off locations. The pickup location refers to the predefined address where the vehicle is made available to the customer before the trip. However, this is not necessarily the same as the actual trip start location, which is only determined when the customer starts the trip. The drop-off location refers to the exact place where the customer ends the trip - this is recorded in real time at trip completion.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Booking-Start-Trip.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Booking-Start-Trip.png" width="45%" />
  </a>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Booking-Paid-Trip.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Booking-Paid-Trip.png" width="45%" />
  </a>
</p>

* Rating Submission
  * After using a vehicle, customers can rate both the vehicle and the provider. These ratings contribute to aggregated values shown in other users' search results.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Booking-Submit-Rating.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/Booking-Submit-Rating.png" width="700px" />
  </a>
</p>

* User Profile
  * Customers can manage personal data such as name, date of birth, address, license type, phone number, email, password etc.. Each user has a possibility to delete his/her account, if there are no unpaid or not cancelled bookings.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/MyAccount-Customer.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/MyAccount-Customer.png" width="700px" />
  </a>
</p>


#### Provider Interface
**Key Features:**

* Dashboard with Live Map and Statistics
  * Providers see all their registered vehicles on an interactive map. A pie chart summarizes current statuses (e.g. available, in use, retired, maintenance etc.).

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/provider-main-page.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/provider-main-page.png" width="700px" />
  </a>
</p>

* Vehicle Registration & Management
  * Providers can register new vehicles by clicking the "Register Vehicle"-button and entering model, identification number, type, billing model, price, address and vehicle restrictions. Vehicles can be edited or deleted via the dashboard.
> **Note:** 
> A certain vehicle can be edited or deleted only if it's neither booked nor in use.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/provider-register-vehicle.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/provider-register-vehicle.png" width="700px" />
  </a>
</p>

* Rating Data
  * Each vehicle contains up-to-date information about its current average rating.
  * Provider has a possibility to see his/her current average rating on the main page.
* Account Management
  * The "My Account" section allows business users to update their company name, contact information, email, password, and optionally payment info.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/provider-account.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/provider-account.png" width="700px" />
  </a>
</p>

* Account Deletion
  * Providers can delete their account. This also removes their vehicles and associated data, such as complete booking, rating and payment information.
> **Note:** 
> An account can be deleted only if all vehicles are neither booked nor in use. For the available ones it's possible to change their status to "Retired".

Both provider and a customer have a possibility to sign in, sign up or logout.

<p>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/sign-in.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/sign-in.png" width="45%" />
  </a>
  <a href="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/sign-up.png">
    <img src="https://raw.githubusercontent.com/FH-Dortmund-Computer-Science/FlexiMove/main/images/sign-up.png" width="45%" />
  </a>
</p>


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
    - Stores vehicle data in Spring H2 in-memory database
    - Implements CRUD operations for vehicle management


- Booking Service

     - Manages the booking lifecycle
     - Stores booking data in H2 in-memory database
     - Implements transactional boundaries for booking operations

- Payment Service

     - Integrates with payment gateways
     - Implements different billing models
     - Ensures PCI compliance for payment processing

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
