# 🚚 Logistics Shipment Tracking System

A full-stack logistics platform for shipment management, driver assignment, delivery tracking, route visualization, and ETA estimation.

Logistics Shipment Tracking System is a full-stack web application designed to help customers, drivers, and operations staff manage and monitor shipments throughout the delivery lifecycle.

The system allows customers to create shipments and track their deliveries, drivers to manage assigned shipments and update delivery information, and operations staff to manage shipments, drivers, and delivery assignments.

The platform also provides public shipment tracking without requiring users to sign in.

---

# 🚨 Problem Statement

Logistics companies manage a large number of shipments, drivers, delivery routes, and status updates every day.

Traditional shipment tracking processes may require customers to contact support for delivery updates, while operations teams may need to manually coordinate drivers and monitor shipment progress.

This can lead to:

- Delayed shipment updates
- Limited visibility into delivery progress
- Manual driver assignment
- Difficulty monitoring active shipments
- Inaccurate or delayed ETA information
- Poor communication between customers, drivers, and operations teams

Our system addresses these challenges by providing a centralized digital platform for shipment creation, driver assignment, tracking, and delivery monitoring.

The system provides:

✓ Customer registration and authentication  
✓ Shipment creation and management  
✓ Driver registration and approval  
✓ Driver assignment  
✓ Shipment status management  
✓ Location-based shipment tracking  
✓ Tracking event history  
✓ Route visualization  
✓ ETA estimation  
✓ Public shipment tracking  
✓ Role-based access control  
✓ Secure JWT authentication  
✓ Automatic tracking refresh  
✓ Driver location and route management  

---

# 💡 Our Solution

The proposed system follows a structured logistics shipment-tracking workflow:

```text
Customer
    ↓
Create Shipment
    ↓
Geocoding
    ↓
Route & ETA Calculation
    ↓
Shipment Created
    ↓
Driver Assignment
    ↓
Pickup
    ↓
Location / Status Updates
    ↓
Tracking Events
    ↓
Delivery
```

---

# 🔄 Workflow Explanation

## 1. Customer

The customer registers and logs into the platform.

The customer can create a shipment by providing the required shipment information, including origin and destination details.

---

## 2. Shipment Creation

When a shipment is created, the backend validates the shipment information.

The origin and destination locations are geocoded into latitude and longitude coordinates.

These coordinates are later used for route visualization, distance calculation, driver eligibility, and ETA estimation.

---

## 3. Geocoding

The system converts shipment origin and destination information into geographical coordinates.

Nominatim is used for shipment-creation geocoding.

```text
Origin / Destination
        ↓
    Nominatim
        ↓
Latitude + Longitude
        ↓
Shipment Location Data
```

---

## 4. Route & ETA Calculation

The system attempts to obtain driving route geometry through OSRM.

The route information is used for map visualization and distance-based ETA calculations.

If routing information is unavailable, the system falls back to a geographical distance calculation.

```text
Origin + Destination
          ↓
     OSRM Routing
          │
     ┌────┴────┐
     │         │
 Available   Unavailable
     │         │
     ▼         ▼
  Driving   Haversine
  Route     Distance
     │         │
     └────┬────┘
          ▼
     ETA Calculation
```

---

## 5. Driver Assignment

Operations staff can view available drivers and assign an eligible driver to a shipment.

Driver eligibility considers information such as:

- Driver approval status
- Driver availability
- Current location
- Location freshness
- Location accuracy
- Distance from the shipment pickup location
- Existing active shipments

---

## 6. Shipment Tracking

After a driver is assigned, the driver can update shipment status and location.

Important changes are recorded as tracking events.

```text
Driver
   ↓
Status / Location Update
   ↓
Backend Validation
   ↓
Shipment Updated
   ↓
Tracking Event Created
   ↓
Customer Tracking Updated
```

---

## 7. Customer Tracking

Customers can view their own shipments and monitor their delivery progress.

The tracking interface provides information such as:

- Shipment status
- Current shipment location
- Route progress
- Estimated delivery
- Tracking event history
- Map visualization

---

## 8. Public Tracking

Users can track shipments using a tracking number without logging into the application.

The public tracking interface provides safe shipment information without exposing sensitive customer or driver contact information.

---

## 9. Delivery

Once the shipment reaches its destination, the shipment status is updated to the appropriate delivered state.

The tracking interface stops polling after delivery.

---

# 🏗️ System Architecture

The system is divided into three major layers:

```text
┌──────────────────────────────────────┐
│              FRONTEND                │
│        React Web Application         │
│                                      │
│ Customer • Driver • Operations       │
│ Tracking • Maps • Dashboards         │
└──────────────────┬───────────────────┘
                   │
                   │ REST API
                   ▼
┌──────────────────────────────────────┐
│               BACKEND                │
│         Node.js + Express API        │
│                                      │
│ Authentication                       │
│ Authorization                        │
│ Shipment Management                  │
│ Driver Management                    │
│ Driver Assignment                    │
│ Tracking                             │
│ ETA Calculation                      │
│ Route Eligibility                    │
└──────────────────┬───────────────────┘
                   │
                   │ Mongoose
                   ▼
┌──────────────────────────────────────┐
│              DATABASE                │
│                MongoDB               │
│                                      │
│ Users                                │
│ Shipments                            │
│ Drivers                              │
│ Tracking Events                      │
└──────────────────────────────────────┘
```

The application also integrates with external mapping and routing services:

```text
                 ShipTrack Backend
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
      Nominatim       OSRM      OpenStreetMap
     Geocoding       Routing       Map Tiles
```

---

# 🖥️ Frontend

The frontend provides the web-based interface through which customers, drivers, and operations staff interact with the system.

The frontend is built using:

- React 19
- Vite
- React Router
- Leaflet
- React Leaflet
- JavaScript
- HTML5
- CSS3

The frontend follows a component-based architecture and provides separate interfaces for different user roles.

---

# 📂 Frontend Structure

```text
frontend/
│
├── package.json
├── vite.config.js
├── index.html
├── .env.example
│
└── src/
    │
    ├── main.jsx
    ├── App.jsx
    │
    ├── api/
    │
    ├── components/
    │
    ├── pages/
    │
    ├── routes/
    │
    ├── services/
    │
    ├── utils/
    │
    └── styles/
```

The exact frontend structure may evolve as the application is developed further.

---

# 📂 Frontend Components

The frontend is organized into reusable components, API communication modules, services, routes, and role-specific pages.

## `src/api/`

Contains the API communication layer used by the frontend to communicate with backend REST APIs.

```text
api/
```

The API layer handles HTTP requests between the React frontend and Express backend.

---

# 🧭 Routing

React Router is used to manage navigation between different parts of the application.

Protected routes restrict access to authenticated users and role-specific functionality.

The major user flows include:

```text
Customer
    ↓
Customer Dashboard
    ↓
Shipments
    ↓
Tracking
```

```text
Driver
    ↓
Driver Dashboard
    ↓
Assigned Shipments
    ↓
Status / Location Updates
```

```text
Operations
    ↓
Operations Dashboard
    ↓
Shipments / Drivers
    ↓
Assignment / Management
```

---

# 👤 Customer Module

The Customer module allows customers to manage their shipments and track deliveries.

Customers can:

- Register
- Login
- View their profile
- Create shipments
- View their own shipments
- Track shipment progress
- View shipment status
- View tracking events
- View estimated delivery information

### Customer Workflow

```text
Customer
    ↓
Register / Login
    ↓
Create Shipment
    ↓
View Shipment
    ↓
Track Delivery
    ↓
Monitor Status / ETA
```

---

# 🚚 Driver Module

The Driver module allows drivers to manage their assigned deliveries.

Drivers can:

- Register as a driver
- Submit a driver application
- Login through the driver interface
- View assigned shipments
- Update shipment status
- Update shipment location
- View route checkpoints
- Manage delivery progress

Driver applications must be approved by operations before the driver becomes available for shipment assignment.

---

# 🛠️ Operations Module

The Operations module provides centralized shipment and driver management.

Operations staff can:

- View shipments
- Update shipment details
- Assign drivers
- View driver applications
- Approve drivers
- Reject drivers
- View drivers
- Update driver information
- Delete drivers
- Monitor shipment progress

The operations team controls important parts of the logistics workflow.

---

# ⚙️ Backend

The backend provides the core business logic and REST APIs required by the frontend.

The backend is built using:

- Node.js
- Express 5
- Mongoose
- MongoDB
- JWT
- bcryptjs

The backend is responsible for:

Authentication  
Authorization  
Customer management  
Driver management  
Shipment management  
Driver assignment  
Tracking  
Tracking event generation  
Geocoding  
Route processing  
ETA calculation  
Driver eligibility  
Password reset  
Database communication  

---

# 📂 Backend Structure

```text
backend/
│
├── package.json
├── .env.example
│
├── src/
│   │
│   ├── server.js
│   │
│   ├── controllers/
│   │   ├── shipmentController.js
│   │   ├── driverController.js
│   │   └── trackingController.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Shipment.js
│   │   ├── Driver.js
│   │   └── TrackingEvent.js
│   │
│   ├── routes/
│   │
│   ├── middleware/
│   │   ├── auth.js
│   │   └── requireRole.js
│   │
│   ├── services/
│   │   ├── eta.js
│   │   ├── geocoding.js
│   │   ├── checkpoints.js
│   │   ├── routeEligibility.js
│   │   ├── shipmentStatus.js
│   │   └── driverAvailability.js
│   │
│   └── utils/
│
└── tests/
```

The structure represents the major backend responsibilities of the application.

---

# 🔌 Backend API Layer

The backend exposes REST APIs through which the frontend communicates with the application.

The major API workflow is:

```text
Authentication
      ↓
Users
      ↓
Shipments
      ↓
Drivers
      ↓
Driver Assignment
      ↓
Tracking
      ↓
Tracking Events
      ↓
Route / ETA Services
```

Authenticated requests use JWT bearer authentication.

---

# 🔐 Authentication & Authorization

ShipTrack uses JWT-based authentication and role-based authorization.

```text
                    Login
                      │
                      ▼
             Authentication
                      │
                      ▼
                  JWT Token
                      │
                      ▼
               Role Validation
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
    Customer        Driver      Operations
        │             │             │
        ▼             ▼             ▼
 Own Shipments    Assigned     Full Shipment
                  Shipments     Management
```

Each role receives access only to the functionality required for its responsibilities.

---

# 🗄️ Database

MongoDB is used as the primary database.

Mongoose is used as the Object Data Modeling layer between the Node.js backend and MongoDB.

The database stores information required for:

- User authentication
- Customer information
- Driver information
- Shipment management
- Driver assignment
- Shipment tracking
- Tracking event history

---

# 📊 Main Database Entities

```text
┌─────────────────┐
│      Users      │
└────────┬────────┘
         │
         ├──────────────────┐
         │                  │
         ▼                  ▼
┌─────────────────┐  ┌─────────────────┐
│    Shipments    │  │     Drivers     │
└────────┬────────┘  └────────┬────────┘
         │                    │
         │                    │
         └─────────┬──────────┘
                   ▼
         ┌───────────────────┐
         │ Tracking Events   │
         └───────────────────┘
```

### Main Entities

| Entity | Purpose |
|---|---|
| Users | Stores user authentication and role information |
| Shipments | Stores shipment and delivery information |
| Drivers | Stores driver information, approval and availability |
| Tracking Events | Stores shipment status/location history |

---

# 📦 Shipment Management

The shipment module manages the shipment lifecycle.

A shipment can contain information such as:

- Tracking number
- Origin
- Destination
- Origin coordinates
- Destination coordinates
- Shipment status
- Assigned driver
- Estimated delivery
- Tracking events
- Current location

The general shipment lifecycle is:

```text
Shipment Created
       ↓
Driver Unassigned
       ↓
Driver Assigned
       ↓
Picked Up
       ↓
In Transit
       ↓
Out for Delivery
       ↓
Delivered
```

---

# 📍 Geocoding Service

The application uses Nominatim to convert shipment locations into geographic coordinates.

```text
Location
    ↓
Nominatim
    ↓
Latitude + Longitude
    ↓
Shipment
```

The coordinates are then used for:

- Map visualization
- Route processing
- Distance calculation
- Driver eligibility
- ETA estimation

---

# 🗺️ Route & Map Integration

ShipTrack integrates with external mapping services.

### OpenStreetMap

OpenStreetMap provides map tile information used for map visualization.

### Nominatim

Nominatim is used for geocoding shipment origin and destination.

### OSRM

OSRM is used to obtain driving route geometry.

The overall route workflow is:

```text
Origin
   │
   ▼
Destination
   │
   ▼
OSRM Routing
   │
   ├─────────────────┐
   │                 │
 Available        Unavailable
   │                 │
   ▼                 ▼
Driving Route     Fallback
   │              Distance
   │                 │
   └────────┬────────┘
            ▼
       Route / ETA
```

If OSRM route geometry is unavailable, the application can fall back to a straight-line representation for map visualization.

---

# 📐 Distance Calculation

The system uses geographical coordinates for distance-related calculations.

The Haversine formula is used when an approximate geographical distance is required.

The basic workflow is:

```text
Latitude / Longitude
          ↓
Haversine Formula
          ↓
Approximate Distance
          ↓
ETA / Driver Eligibility
```

The Haversine distance represents the approximate great-circle distance between two geographical coordinates.

---

# ⏱️ ETA Calculation

The system provides an estimated delivery time based on shipment distance and configurable ETA parameters.

The system attempts to use routing information and can use a distance-based fallback when routing information is unavailable.

```text
Origin + Destination
          ↓
Route / Distance
          ↓
ETA Calculation
          ↓
Estimated Delivery
```

ETA-related configuration can include:

- Minimum ETA days
- Distance per day
- Unassigned shipment buffer
- Delay threshold

These parameters can be configured through environment variables.

---

# 🚚 Driver Eligibility & Assignment

Operations staff can assign drivers to shipments.

The system evaluates driver information before assignment.

```text
Driver
  │
  ├── Approved?
  │
  ├── Available?
  │
  ├── Active Shipment?
  │
  ├── Location Fresh?
  │
  ├── Location Accurate?
  │
  └── Within Pickup Radius?
          │
          ▼
      Eligible Driver
```

Important configuration parameters include:

- `DRIVER_ORIGIN_RADIUS_KM`
- `DRIVER_LOCATION_MAX_AGE_MINUTES`
- `DRIVER_MAX_LOCATION_ACCURACY_METERS`

This helps prevent assignment decisions based on stale or inaccurate driver-location information.

---

# 📍 Tracking System

The tracking system records shipment status and location changes.

When a driver or operations user updates shipment tracking information, the backend can create a tracking event when the relevant information changes.

```text
Driver / Operations Update
          ↓
Status / Location
          ↓
Backend Validation
          ↓
Shipment Updated
          ↓
Tracking Event Created
          ↓
Customer Tracking Updated
```

Tracking events provide a historical record of shipment progress.

---

# 🌐 Public Tracking

ShipTrack provides public shipment tracking without requiring authentication.

Users can enter a shipment tracking number to view safe tracking information.

```text
Tracking Number
       ↓
Public Tracking API
       ↓
Shipment Status
       ↓
Current Location
       ↓
Route Progress
       ↓
ETA
       ↓
Tracking Event History
```

The public tracking response intentionally avoids exposing:

- Customer contact information
- Driver contact information
- Internal database record IDs

This provides useful tracking information while limiting sensitive data exposure.

---

# 🔄 Real-Time Tracking Experience

The application provides a near-real-time tracking experience through periodic polling.

Public and customer tracking pages refresh tracking information approximately every five seconds.

```text
Tracking Page
      │
      ▼
Request Tracking Data
      │
      ▼
Update Status / Map
      │
      ▼
Update Vehicle Marker
      │
      ▼
Wait 5 Seconds
      │
      ▼
Request Again
      │
      ▼
Continue Until Delivery
```

The vehicle marker is animated and tracking events can be updated without requiring a complete page refresh.

Polling stops after delivery.

---

# 📡 Frontend–Backend Communication

The frontend communicates with the backend using REST APIs.

```text
┌─────────────────────┐
│      React UI       │
└──────────┬──────────┘
           │
           │ HTTP / REST API
           ▼
┌─────────────────────┐
│   Node + Express    │
│       Backend       │
└──────────┬──────────┘
           │
           │ Mongoose
           ▼
┌─────────────────────┐
│      MongoDB        │
│      Database       │
└─────────────────────┘
```

The frontend uses the backend API for:

- Authentication
- Shipment creation
- Shipment retrieval
- Driver management
- Driver assignment
- Tracking
- Tracking events
- User information

---

# 📊 Dashboard Overview

The application provides role-specific interfaces.

## Customer Dashboard

Provides:

- Customer profile
- Shipment overview
- Shipment creation
- Shipment status
- Tracking information
- ETA
- Tracking events

## Driver Dashboard

Provides:

- Driver information
- Assigned shipments
- Shipment status
- Current location
- Route checkpoints
- Delivery progress

## Operations Dashboard

Provides:

- Shipment management
- Driver management
- Driver applications
- Driver approval/rejection
- Driver assignment
- Shipment status management
- Shipment monitoring

---

# 🔑 API Endpoints

The major API endpoints include:

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register customer |
| POST | `/api/auth/login` | Public | Login and receive JWT |
| GET | `/api/auth/me` | Authenticated | Get current user |
| POST | `/api/auth/forgot-password` | Public | Request password reset |
| POST | `/api/auth/verify-otp` | Public | Verify OTP |
| POST | `/api/auth/reset-password` | Public | Reset password |
| POST | `/api/shipments` | Customer / Operations | Create shipment |
| GET | `/api/shipments` | Authenticated | List visible shipments |
| GET | `/api/shipments/:id` | Authenticated | Get shipment |
| PUT | `/api/shipments/:id` | Operations | Update shipment |
| PUT | `/api/shipments/:id/assign` | Operations | Assign driver |
| DELETE | `/api/shipments/:id` | Operations | Delete shipment |
| GET | `/api/tracking/public/:trackingNumber` | Public | Public tracking |
| GET | `/api/tracking/:trackingNumber` | Authenticated | Get tracking |
| GET | `/api/tracking/:trackingNumber/events` | Authenticated | Get tracking events |
| PUT | `/api/tracking/:trackingNumber/status` | Driver / Operations | Update tracking |
| POST | `/api/drivers/signup` | Public | Driver application |
| GET | `/api/drivers/pending` | Operations | View pending drivers |
| POST | `/api/drivers/:id/approve` | Operations | Approve driver |
| POST | `/api/drivers/:id/reject` | Operations | Reject driver |
| GET | `/api/drivers` | Operations | List drivers |
| PUT | `/api/drivers/:id` | Operations | Update driver |
| DELETE | `/api/drivers/:id` | Operations | Delete driver |

All authenticated requests require:

```text
Authorization: Bearer <JWT_TOKEN>
```

---

# 🔐 Security Considerations

The application incorporates security-focused design principles such as:

- JWT authentication
- Password hashing using bcryptjs
- Role-based authorization
- Protected API routes
- Protected frontend routes
- Role-scoped shipment visibility
- Backend authorization checks
- CORS configuration
- Environment-based configuration
- Public tracking data minimization
- Rate limiting for public tracking

Sensitive configuration values such as database credentials and JWT secrets should be stored in environment variables and must not be committed to the repository.

---

# 🧪 Testing

The project includes automated testing for backend and frontend components.

## Backend

Backend testing uses:

- Jest
- Supertest
- MongoDB Memory Server

Example:

```bash
cd backend
npm test
npm run lint
npm run build
```

The backend tests can use an isolated in-memory MongoDB environment.

## Frontend

Frontend testing uses:

- Vitest
- React Testing Library

Example:

```bash
cd frontend
npm test -- --maxWorkers=1
npm run lint
npm run build
```

Testing covers important application functionality including API behavior, authentication, shipment operations, tracking, and frontend components.

---

# 🎯 Project Objectives

The primary objectives of this project are to:

- Digitize shipment management
- Provide transparent shipment tracking
- Reduce dependence on manual status updates
- Allow customers to monitor deliveries
- Help operations teams manage shipments efficiently
- Enable structured driver assignment
- Maintain shipment tracking history
- Provide route visualization
- Estimate delivery times
- Provide public shipment tracking
- Implement role-based access control
- Provide a scalable foundation for future logistics intelligence

The system is designed to provide a centralized platform connecting customers, drivers, and logistics operations.

---

# 📈 Current System Capabilities

The current implementation focuses on the core logistics workflow, including:

- Customer authentication
- Driver registration
- Driver approval
- Operations authentication
- Shipment creation
- Shipment management
- Driver assignment
- Shipment status updates
- Driver location updates
- Tracking event generation
- Public shipment tracking
- Customer shipment tracking
- Route visualization
- Geocoding
- ETA estimation
- Driver eligibility
- Password reset
- Role-based authorization
- REST API integration
- MongoDB database integration

---

# 🔮 Future Enhancements

The current system provides a strong foundation for adding more advanced logistics intelligence.

Potential future improvements include:

### 🤖 Machine-Learning-Based ETA Prediction

A machine learning model can be introduced to predict delivery time using historical shipment data.

Potential features could include:

- Distance
- Route
- Traffic conditions
- Shipment type
- Time of day
- Day of week
- Driver history
- Historical delivery duration
- Weather conditions
- Number of route checkpoints

The future workflow could be:

```text
Historical Shipment Data
          ↓
Data Cleaning & Feature Engineering
          ↓
ML Model Training
          ↓
ETA Prediction Model
          ↓
New Shipment
          ↓
Predicted Delivery Time
```

The ML model would eventually complement or replace the current rule-based ETA estimation once sufficient historical data is available.

---

### 📊 Delivery Delay Prediction

A machine learning model could predict whether a shipment is likely to be delayed.

```text
Shipment Data
      ↓
Route Data
      ↓
Driver Data
      ↓
Historical Delivery Data
      ↓
ML Model
      ↓
Delay Probability
      ↓
Early Warning
```

This could allow operations teams to identify potentially delayed shipments before the expected delivery date.

---

### 🧠 Intelligent Driver Assignment

Future versions could use historical delivery performance and geographical information to recommend suitable drivers.

Potential factors:

- Driver location
- Distance from pickup
- Current workload
- Historical delivery time
- Route familiarity
- Availability
- Delivery success rate

```text
Shipment
    +
Available Drivers
    ↓
Feature Analysis
    ↓
Recommendation Model
    ↓
Best-Suited Driver
```

---

### 🗺️ Route Optimization

The system could be extended to optimize routes for drivers handling multiple shipments.

Potential objectives include:

- Reducing travel distance
- Reducing delivery time
- Minimizing fuel consumption
- Improving delivery sequence
- Handling multiple destinations

---

### 🔔 Intelligent Delivery Notifications

Future versions could provide automated notifications for:

- Shipment pickup
- Shipment in transit
- Shipment approaching destination
- Delivery delay
- Shipment delivered

---

### 📊 Advanced Logistics Analytics

Future dashboards could provide:

- Average delivery time
- On-time delivery rate
- Driver performance
- Shipment volume
- Delay rate
- Average distance travelled
- Regional delivery statistics
- Monthly logistics trends

---

### 🧠 Predictive Logistics

The long-term goal could be to transform ShipTrack from a tracking platform into a predictive logistics platform.

```text
                  SHIPTRACK
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
   Tracking       Analytics     Prediction
        │             │             │
        ▼             ▼             ▼
   Current        Historical       Future
   Status           Data          Insights
                                      │
                         ┌────────────┼────────────┐
                         │            │            │
                         ▼            ▼            ▼
                       ETA          Delay       Driver
                    Prediction    Prediction   Recommendation
```

---

# 🛠️ Technology Stack

## Frontend

- React 19
- Vite
- JavaScript
- React Router
- Leaflet
- React Leaflet
- HTML5
- CSS3

## Backend

- Node.js
- Express 5
- REST APIs
- JWT
- bcryptjs

## Database

- MongoDB
- Mongoose

## External Services

- Nominatim — Geocoding
- OSRM — Route geometry
- OpenStreetMap — Map tiles

## Testing

- Jest
- Supertest
- MongoDB Memory Server
- Vitest
- React Testing Library

---

# 📡 External Service Integration

ShipTrack uses external services for geographical and routing functionality.

```text
                    ShipTrack
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
      Nominatim       OSRM      OpenStreetMap
          │            │            │
      Geocoding      Routing      Map Tiles
          │            │            │
          └────────────┼────────────┘
                       ▼
                 Tracking UI
```

The application does not host these external services itself.

Internet access is therefore required for geocoding, route geometry, and map tiles.

---

# 📌 Project Status

🚧 **MVP / Academic / Portfolio Project**

The current implementation focuses on demonstrating the core workflow of a Logistics Shipment Tracking System, including:

- Customer management
- Driver management
- Operations management
- Shipment creation
- Driver assignment
- Shipment tracking
- Tracking event history
- Public tracking
- Route visualization
- ETA estimation
- Geocoding
- Role-based authorization
- REST APIs
- MongoDB integration

Future development can extend the platform with machine-learning-based ETA prediction, delay prediction, route optimization, advanced analytics, and intelligent driver assignment.

---

# 🎓 Project Use Case

This project demonstrates how modern full-stack development, REST APIs, database systems, authentication, geographical services, route processing, and real-time tracking concepts can be combined to build a logistics management platform.

The system provides a foundation that can be further extended into a predictive logistics platform using historical shipment data and machine learning.

---

# 🏆 Key Benefits

| Benefit | Description |
|---|---|
| 📦 Shipment Management | Provides centralized shipment creation and management |
| 📍 Shipment Tracking | Allows customers to monitor shipment progress |
| 🚚 Driver Management | Allows operations teams to manage and assign drivers |
| 🗺️ Route Visualization | Displays shipment routes and geographical information |
| ⏱️ ETA Estimation | Provides estimated delivery information |
| 🌐 Public Tracking | Allows tracking without requiring login |
| 🔐 Role-Based Access | Restricts functionality based on user roles |
| 📊 Tracking History | Maintains shipment status and event history |
| ⚙️ Centralized Operations | Helps operations teams manage logistics workflows |
| 📈 Extensible Architecture | Provides a foundation for future analytics and ML capabilities |

---

# 🛠️ Complete Project Structure

```text
ShipTrack-Logistics/
│
├── backend/
│   │
│   ├── package.json
│   ├── .env.example
│   │
│   ├── src/
│   │   ├── server.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── shipmentController.js
│   │   │   ├── driverController.js
│   │   │   └── trackingController.js
│   │   │
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Shipment.js
│   │   │   ├── Driver.js
│   │   │   └── TrackingEvent.js
│   │   │
│   │   ├── routes/
│   │   │
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   └── requireRole.js
│   │   │
│   │   ├── services/
│   │   │   ├── eta.js
│   │   │   ├── geocoding.js
│   │   │   ├── checkpoints.js
│   │   │   ├── routeEligibility.js
│   │   │   ├── shipmentStatus.js
│   │   │   └── driverAvailability.js
│   │   │
│   │   └── utils/
│   │
│   └── tests/
│
├── frontend/
│   │
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── .env.example
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       │
│       ├── api/
│       ├── components/
│       ├── pages/
│       ├── routes/
│       ├── services/
│       ├── utils/
│       └── styles/
│
├── shared/
│
├── start-dev.bat
├── start-dev.sh
├── .gitignore
└── README.md
```

---

# 🚀 Future Vision

ShipTrack is designed as a foundation for a more intelligent logistics management platform.

The future system can combine:

```text
Shipment Tracking
       +
Historical Data
       +
Geographical Data
       +
Driver Performance
       +
Route Information
       +
Machine Learning
       ↓
Predictive Logistics
```

This could enable:

- More accurate ETA prediction
- Early delay detection
- Intelligent driver recommendations
- Route optimization
- Delivery performance analytics
- Predictive operational insights

The long-term objective is to move from simply **tracking where a shipment is** to helping logistics teams **predict what is likely to happen next and make better operational decisions**.
