

<div align="center">

# 🚗 GoTogether

### Share Rides. Save More. Travel Together.

A ride-pooling frontend prototype designed to bring passengers and drivers together through a simple, role-based ride-sharing experience.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Axios](https://img.shields.io/badge/Axios-HTTP_Client-5A29E4)](https://axios-http.com/)
[![Status](https://img.shields.io/badge/Status-Frontend_Prototype-orange)]()

</div>

---

## 📌 About the Project

**GoTogether** is a ride-pooling application concept focused on making everyday travel more affordable and convenient by helping people share rides.

The application provides separate experiences for passengers and drivers. Passengers can explore ride options and proceed through a booking-oriented flow, while drivers can enter ride details and manage the request flow through a dedicated dashboard.

This repository currently contains the **React frontend prototype**. It demonstrates the application's screens, navigation, forms, and user flows; it should not be considered a production-ready ride-booking service.

## ✨ Application Preview

Add your application screenshots to the repository under `docs/images/` using the filenames below.

### 🏠 Landing Page

<p align="center">
  <img src="Landing_Page.png" alt="GoTogether Landing Page" width="90%">
</p>

### 🧑‍💼 Passenger Pooling

<p align="center">
  <img src="Passenger_CarPooling.png" alt="GoTogether Passenger Dashboard" width="90%">
</p>

### 🚘 Driver Posting Ride

<p align="center">
  <img src="Driver_Posting_Ride.png" alt="GoTogether Driver Dashboard" width="90%">
</p>

## 🚀 Features & User Flows

- **Passenger and Driver Experiences** – Separate dashboard areas for the two user roles.
- **Ride Search Interface** – Enter journey details and view matching driver options in the passenger flow.
- **Post a Ride** – Drivers can enter pickup and destination details, date, time, passenger capacity, and transport mode.
- **Ride Request Flow** – Interface screens for viewing available drivers and moving through a booking-request experience.
- **Ride Management Screens** – Dedicated pages for ride details, active rides, and waiting requests.
- **Rewards Interface** – A dedicated section for displaying ride-related rewards.
- **Payment and Feedback Screens** – UI pages for payment flow, payment success, and ride ratings.
- **Profile and Account Screens** – Login, signup, role selection, and profile interfaces.

Some flows use local or simulated data. Backend-dependent actions such as authentication, persistent ride booking, payment processing, and reward calculations are not fully implemented in this repository.

## 🧰 Tech Stack

| Technology | Usage |
|---|---|
| React 19 | Component-based user interface |
| JavaScript | Application logic and interactions |
| React Router DOM | Client-side navigation |
| Axios | HTTP client and API integration scaffolding |
| React Context API | Shared authentication state |
| Ant Design | UI components and icons |
| Material UI | UI components and icons |
| React Icons | Icon library |
| CSS | Page layouts and styling |

## 📁 Project Structure

```text
GoTogether/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── Assets/
│   ├── components/
│   │   ├── Driver-Dashboard/
│   │   ├── Landing/
│   │   └── Passenger-Dashboard/
│   ├── context/
│   │   └── AuthContext.js
│   ├── pages/
│   │   ├── ActiveRide.js
│   │   ├── AvailableDrivers.js
│   │   ├── Payment.js
│   │   ├── PostRide.js
│   │   ├── Profile.js
│   │   ├── Rating.js
│   │   ├── RideDetails.js
│   │   └── ...
│   ├── Service/
│   │   └── api.js
│   ├── App.css
│   ├── App.js
│   └── index.js
├── docs/
│   └── images/
│       ├── landing-page.png
│       ├── passenger-dashboard.png
│       └── driver-dashboard.png
├── package.json
└── README.md
```

## ⚙️ Getting Started

Follow these steps to run the frontend locally.

### Prerequisites

- [Node.js](https://nodejs.org/) (includes npm)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/NithinKumarHS/GoTogether.git
```

### 2. Navigate to the Project Folder

```bash
cd GoTogether
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Development Server

```bash
npm start
```

The React development server will start. Open the local URL shown in your terminal (Create React App typically uses `http://localhost:3000`).

### 5. Create a Production Build

```bash
npm run build
```

## 🔌 API Integration

The project includes an Axios service module at `src/Service/api.js` with example calls for authentication, ride booking, rewards, pooling, and signup.

The API service is configured to use:

```text
http://localhost:5000/api
```

A compatible backend must be implemented and running at that address before those API calls can work. The repository's current `app.py` is empty, so the API service module should be treated as integration scaffolding rather than a working backend.

## 🛠️ Current Prototype Scope

To make the current implementation clear:

- The application is primarily a **React frontend prototype**.
- The current authentication context contains a hardcoded demo login and a signup placeholder; it is not production authentication.
- Some ride-request interactions are simulated in the frontend.
- The Axios service layer defines example backend requests, but a functioning backend is not included here.
- Payment, rewards, and other backend-dependent operations should be treated as interface flows unless connected to real services.

## 🔮 Future Enhancements

- Implement a backend for user accounts, ride listings, and booking requests.
- Connect the frontend to persistent database storage.
- Add secure authentication, authorization, and input validation.
- Integrate a real payment provider before enabling actual transactions.
- Implement and verify reward calculations and ride-history tracking.
- Add automated tests for key passenger and driver flows.

## 👥 Contributors

This project was developed collaboratively.

- [Nithin Kumar](https://github.com/NithinKumarHS)

---

<div align="center">

### GoTogether — Making Shared Journeys Simpler. 🚗

</div>
