# HOSPITAL MANAGEMENT SYSTEM

This is a Hospital Management System built using the MERN Stack (MongoDB, Express, React, Node.js). It is a web-based application that allows hospital staff to manage patient records, appointments, and billing information.

## Features

- User authentication and authorization
- User management (Add, Update, Delete)
- Patient management (Add, Update, Delete)
- Doctor management (Add, Update, Delete)
- Demonstration treatment list by specialty with clearly labeled sample fees
- Appointment scheduling
- Emergency ambulance requests with pinned pickup location and driver tracking
- Billing and payment management
- Dashboard with key performance indicators (KPIs) and analytics

## Configure MongoDB

The backend reads its MongoDB connection string from `MONGOCONNECTION`.

1. Install and start MongoDB locally, or create a MongoDB Atlas cluster.
2. Copy `server/.env.example` to `server/.env`.
3. Set `MONGOCONNECTION` in `server/.env` to your MongoDB URI. For Atlas, use the connection string provided by Atlas and replace its username, password, and database name as needed. Keep this file private; it is excluded from version control.
4. Keep the backend on port `3000` (the client sends API requests there), then start it from the `server` directory with `npm start`. It will only start accepting requests after it connects to MongoDB.

For a local MongoDB server, the example URI connects to the `hospital_management` database on `127.0.0.1:27017`.

To populate the database with clearly labeled development records, run `npm run seed:demo` from the `server` directory. This creates demo patient and doctor accounts, profiles, medicines, an appointment, and a prescription. The demo accounts are `hms-demo-patient` and `hms-demo-doctor`; their respective passwords are `DemoPatient123!` and `DemoDoctor123!`. Do not use these accounts in production. Re-running the command replaces only records associated with those demo accounts and demo medicine names.

All registered patients can request an ambulance using their browser location or entered coordinates. A booking remains pending until hospital staff confirm dispatch; the 10-minute arrival time is a target only, not guaranteed. Opening the map sends the pinned coordinates to OpenStreetMap. Rapido booking is not integrated because no official Rapido API access is configured.

## Run the frontend

Start the backend from `server` with `npm start`, then start the React app from `client` with `npm start`. The frontend runs at `http://localhost:3001` and connects to the backend at `http://localhost:3000`. These ports are configured in the ignored `server/.env` and `client/.env` files.

## Screenshots

### Dashboards

#### Admin Dashboard

<img width="1440" alt="Screenshot 2023-04-01 at 7 21 03 PM" src="https://user-images.githubusercontent.com/33474725/230932009-1f98b4d4-d0fd-41ca-b91d-79eae357c2fd.png">


#### Doctor Dashboard

<img width="1440" alt="Screenshot 2023-04-10 at 11 26 09 AM" src="https://user-images.githubusercontent.com/33474725/230932582-66d70e89-1d98-4cf4-b25e-87659e47681a.png">

#### User Management

<img width="1440" alt="Screenshot 2023-04-10 at 11 38 41 AM" src="https://user-images.githubusercontent.com/33474725/230936115-8ad23e01-38a0-4371-bd87-a7744f900d92.png">


#### Appointments Page

<img width="1439" alt="Screenshot 2023-04-10 at 11 34 00 AM" src="https://user-images.githubusercontent.com/33474725/230934185-958f66d1-d88b-40f5-a53b-df854c022975.png">

#### Prescriptions
<img width="1440" alt="Screenshot 2023-04-10 at 11 41 34 AM" src="https://user-images.githubusercontent.com/33474725/230936853-3df4cb40-fc53-4224-bb3c-7476a376765c.png">

#### Login Page

<img width="1440" alt="Screenshot 2023-04-10 at 11 35 51 AM" src="https://user-images.githubusercontent.com/33474725/230934880-defc60d5-59cf-47e7-ab2c-4f343ca6f106.png">

#### Register Page

<img width="1440" alt="Screenshot 2023-04-10 at 11 37 24 AM" src="https://user-images.githubusercontent.com/33474725/230935305-87750fda-d25c-486e-99de-12e8af936795.png">
