::: {align="center"}
# 🌊 JalRakshak

### AI-Powered Urban Flood Safety & Emergency Response System

**Helping citizens access flood-safety information, request emergency
assistance, and track response status.**

[![Live
Website](https://img.shields.io/badge/Live%20Website-Open%20JalRakshak-0A7B5E?style=for-the-badge)](https://jalrakshak-9i1p.onrender.com)
[![Admin
Dashboard](https://img.shields.io/badge/Admin%20Dashboard-Open-2457A7?style=for-the-badge)](https://jalrakshak-9i1p.onrender.com/admin.html)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/Md-sajid1119/JalRakshak)
:::

------------------------------------------------------------------------

## 📌 About the Project

**JalRakshak** is a web-based flood-safety and emergency-response
platform designed to support citizens during urban flooding situations.

It brings together flood-safety information, AI-assisted flood-image
analysis, map-based route guidance, emergency help requests, request
tracking, and an administrative dashboard.

The project is built using **HTML, CSS, JavaScript, Node.js, Express.js,
MongoDB, Mongoose, Leaflet, OpenStreetMap, and Gemini AI integration**.

## 🌐 Live Application

  -------------------------------------------------------------------------------------------------------------
  Application             Description             Link
  ----------------------- ----------------------- -------------------------------------------------------------
  Citizen Website         Access flood-safety     [Open Website](https://jalrakshak-9i1p.onrender.com)
                          information and citizen 
                          features.               

  Admin Dashboard         Open the administrator  [Open Admin
                          login and dashboard.    Dashboard](https://jalrakshak-9i1p.onrender.com/admin.html)

  GitHub Repository       View the source code.   [View Repository](https://github.com/Md-sajid1119/JalRakshak)
  -------------------------------------------------------------------------------------------------------------

> **Hosting note:** The live application is hosted on Render. If it has
> been inactive, the first visit may take a little time while the
> service starts.

## 🔐 Public Demo Admin Login

Use these demo credentials to explore the Government Admin Dashboard:

  Detail         Demo Credential
  -------------- -----------------
  **Admin ID**   `Govadmin1`
  **Password**   `admin123`

**[Open Admin
Dashboard](https://jalrakshak-9i1p.onrender.com/admin.html)**

> These credentials are published for demonstration purposes. Anyone who
> can view this README may be able to sign in with this account. Use
> only a demo account with non-sensitive data and limited permissions.

------------------------------------------------------------------------

## 🚨 Problem Statement

During urban flooding, people may face:

-   Flooded roads and underpasses
-   Rapidly increasing water levels
-   Open drains and unsafe areas
-   Electrical hazards
-   Difficulty identifying safer routes
-   Delays in communicating emergency situations to authorities

General navigation systems may not always contain timely information
about temporary flood hazards.

**JalRakshak aims to provide a dedicated platform** where citizens can
access safety guidance, review flood conditions, find safer-route
information, and send emergency help requests to an administrative
response system.

## 💡 How JalRakshak Helps

The platform connects two main areas:

### 👥 Citizen Side

Citizens can:

-   View flood-safety information.
-   Check flood conditions.
-   Upload a flood image for analysis.
-   Get safety recommendations.
-   Access map-based safer-route guidance.
-   Submit an emergency **Request Help**.
-   Receive a unique request ID.
-   Track the status of an emergency request.

### 🛡️ Admin Side

Authorized administrators can:

-   Log in to the dashboard.
-   View incoming emergency requests.
-   Review request details and location information.
-   Search and manage requests.
-   Accept emergency requests.
-   Mark requests as completed.
-   Manage government administrator accounts (Main Admin).
-   Monitor administrative activity.

------------------------------------------------------------------------

## ✨ Key Features

### 1. 🌧️ Flood Safety Analysis

Users can provide flood-related information and upload a flood image.
The system can provide:

-   Danger level
-   Estimated water level
-   Safety advice
-   Flood-related warnings

Gemini AI integration supports AI-assisted flood-image analysis when the
API configuration is available.

### 2. 🗺️ Safe Route Guidance

JalRakshak provides a map-based route-guidance interface using
**Leaflet.js** and **OpenStreetMap**. The prototype demonstrates
safe-route visualization and flood-safety points.

### 3. 🆘 Emergency Help Requests

Citizens can submit an emergency request with details such as:

-   Name
-   Mobile number
-   Emergency details
-   Location

Each request receives a unique ID in this format:

``` text
JR-XXXXXX
```

The ID can be used to identify and track the request.

### 4. 📍 Location-Based Requests

The emergency request workflow supports capturing the user's location so
the response team can identify where assistance is required. Request
information is stored in MongoDB and made available through the
administrative dashboard.

### 5. 📊 Admin Dashboard

The dashboard provides a centralized interface for handling emergency
requests. Administrators can:

-   View pending requests
-   Accept requests
-   Complete requests
-   Delete requests when required
-   Search requests
-   Review request details
-   Monitor request status

#### Request Workflow

``` text
Citizen
   │
   ▼
Request Help
   │
   ▼
Unique Request ID
   │
   ▼
MongoDB
   │
   ▼
Admin Dashboard
   │
   ▼
Pending → Accepted → Completed
```

### 6. 👨‍💼 Government Administrator Management

The backend supports multiple administrator accounts.

**Main Admin** - Manage government administrators - Enable or disable
administrator accounts - Delete administrator accounts - Manage
administrator passwords - Monitor administrative activity

**Government Admin** - Log in to the dashboard - View and handle
emergency requests - Update request status - Manage their own password

### 7. 📝 Activity Logging

Administrative actions can be recorded by the activity-logging system,
including:

-   Administrator ID
-   Username
-   Action
-   Request ID
-   Details
-   Timestamp

This helps provide accountability when emergency requests are handled.

------------------------------------------------------------------------

## 🧰 Technology Stack

  Technology        Purpose
  ----------------- ----------------------------------
  HTML5             Frontend structure
  CSS3              User interface styling
  JavaScript        Frontend functionality
  Node.js           Backend runtime
  Express.js        Server and REST API
  MongoDB           Database
  Mongoose          MongoDB object modeling
  Express Session   Admin session management
  Leaflet.js        Interactive maps
  OpenStreetMap     Map data
  Gemini AI         AI-assisted flood-image analysis

## 🏗️ System Architecture

``` text
                  ┌──────────────────────┐
                  │   Citizen Browser    │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │    JalRakshak UI     │
                  │   HTML / CSS / JS    │
                  └──────────┬───────────┘
                             │
                        HTTP / REST API
                             │
                             ▼
                  ┌──────────────────────┐
                  │   Node.js + Express  │
                  │       Backend        │
                  └──────────┬───────────┘
                             │
             ┌───────────────┼────────────────┐
             ▼               ▼                ▼
       ┌──────────┐    ┌───────────┐    ┌────────────┐
       │ MongoDB  │    │ Gemini AI │    │  Leaflet   │
       │ Database │    │Integration│    │    Map     │
       └──────────┘    └───────────┘    └────────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │   Admin Dashboard    │
                  │  Main / Govt Admins  │
                  └──────────────────────┘
```

## 🖼️ Screenshots

Screenshots from the running application can be added here. Place the
actual images in a `screenshots/` folder in the repository, then
uncomment and update the examples below.

``` md
<!--
![JalRakshak Citizen Website](screenshots/citizen-website.png)
![JalRakshak Admin Dashboard](screenshots/admin-dashboard.png)
![Flood Safety Map](screenshots/flood-safety-map.png)
-->
```

*Only add genuine screenshots captured from the JalRakshak application.*

## 📂 Project Structure

``` text
JalRakshak/
│
├── public/
│   ├── index.html
│   ├── script.js
│   ├── admin.html
│   └── README.txt
│
├── server.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## ⚙️ Run the Project Locally

### Prerequisites

Make sure you have installed:

-   [Node.js](https://nodejs.org/)
-   [MongoDB](https://www.mongodb.com/try/download/community)
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/Md-sajid1119/JalRakshak.git
cd JalRakshak
```

### 2. Install dependencies

``` bash
npm install
```

### 3. Start MongoDB

Make sure your local MongoDB service is running. The documented local
database URL is:

``` text
mongodb://127.0.0.1:27017/jalrakshak
```

### 4. Configure environment variables

Create a `.env` file in the project root:

``` env
MONGODB_URI=mongodb://127.0.0.1:27017/jalrakshak
GEMINI_API_KEY=your_gemini_api_key
SESSION_SECRET=replace_with_a_long_random_secret
```

Keep `.env` private. Never commit API keys, database credentials, or
production secrets to GitHub.

### 5. Start the server

``` bash
node server.js
```

Open the application in your browser:

``` text
http://localhost:3000
```

------------------------------------------------------------------------

## 🔒 Security Notes

JalRakshak is a working prototype intended for demonstration and
portfolio purposes. Before using it for real emergency operations,
review and strengthen production security, including:

-   HTTPS and secure cookie configuration
-   Strong, environment-based session secrets
-   Rate limiting and input validation
-   CSRF protection
-   Strong password hashing and password policies
-   Authentication and role-based authorization
-   Secure image/file upload handling
-   Database access controls
-   Production monitoring and logging

**Important:** The demo Government Admin credentials shown above are
public. Do not use that account for real emergency operations or store
sensitive information in it. Rotate or disable the demo credentials if
they are no longer needed.

## 🧪 Tested Workflow

The project workflow documented for local testing:

``` text
Mobile / Desktop User
        ↓
JalRakshak Website
        ↓
Flood Safety / Analysis
        ↓
Request Help
        ↓
Request ID Generated
        ↓
Request Stored in MongoDB
        ↓
Admin Dashboard
        ↓
Pending → Accept → Complete
```

The citizen-to-backend-to-database-to-admin workflow has been tested in
the local development environment.

## 🎯 Project Goals

JalRakshak focuses on bringing together:

-   Flood-safety information
-   AI-assisted image analysis
-   Map-based guidance
-   Citizen emergency reporting
-   Location-aware emergency requests
-   Centralized administrative response

The goal is to provide a simple interface that can be understood and
used quickly during emergency situations.

## 🚀 Future Improvements

Possible future development includes:

-   Real-time government or civic flood-sensor integration
-   CCTV-based flood monitoring
-   Real-time weather API integration
-   Advanced flood-depth estimation
-   Dynamic flood-safe routing
-   Multilingual voice assistance
-   SMS and notification alerts
-   Verified volunteer assistance
-   Shelter and safe-zone mapping
-   Real-time emergency-response tracking
-   Mobile application
-   Advanced analytics and monitoring

*These are planned improvements and are not represented as fully
implemented features of the current prototype.*

## 👨‍💻 Developer

**Md Sajid Ansari**\
Computer Science Engineering

**Technologies and skills demonstrated:**

`HTML` · `CSS` · `JavaScript` · `Node.js` · `Express.js` · `MongoDB` ·
`Mongoose` · `REST APIs` · `Sessions` · `Leaflet Maps` ·
`AI API Integration` · `Git` · `GitHub`

-   **GitHub:** [Md-sajid1119](https://github.com/Md-sajid1119)
-   **Project Repository:**
    [JalRakshak](https://github.com/Md-sajid1119/JalRakshak)

## 📌 Project Status

**Working Prototype**

JalRakshak demonstrates a flood-safety and emergency-response workflow
with citizen-side features, MongoDB-backed emergency requests, and an
administrative dashboard.

## ⭐ Why JalRakshak?

Flood emergencies require information that is quick to understand and
easy to act on. JalRakshak explores how **AI-assisted analysis, maps,
citizen reporting, and centralized emergency management** can be brought
together in one platform to support flood safety and emergency response.

## 📜 License

This project is provided for educational, demonstration, and portfolio
purposes.
