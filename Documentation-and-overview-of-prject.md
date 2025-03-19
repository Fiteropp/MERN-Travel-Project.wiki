Arieval Travel Agency Website

Welcome to the Arieval Travel Agency Website, a vocational school project designed to showcase a fully functional travel agency platform. This web application allows users to browse destinations, book accommodation, and explore exciting travel possibilities. It is built using the MERN Stack (MongoDB, Express, React, Node.js) with Vite for the frontend.

Table of Contents

- Features
- Tech Stack
- DataBase Schemas and Relations
- Installation
- Usage
- Folder Structure
- API endpoints
- Deployment

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Features**

- User Authentication: Sign up, log in, and secure user sessions.
- Dynamic Destinations: Explore a list of destinations stored in the database.
- Booking: Book rooms with ease.
- Admin Panel: Manage destinations, users, and bookings (if implemented).
- Responsive Design: Optimized for desktop and mobile devices.

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Tech Stack**

**Frontend**

- React.js: Component-based UI development
- Vite: Lightning-fast development build tool
- CSS: Styling and layout

**Backend**

- Node.js: JavaScript runtime environment
- Express.js: Web framework for API development
- MongoDB: NoSQL database
- Mongoose: Object Data Modeling (ODM) for MongoDB

**Testing**

- Jest: Unit testing

**Technology Choice Justification**

The MERN stack was chosen due to its efficiency in developing full-stack JavaScript applications.

- MongoDB's flexible schema allowed easy scalability.
- Express.js simplifies backend development with its minimalistic framework.
- React.js provides a dynamic and interactive UI experience.
- Render offers easy deployment for full-stack applications.

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Database Schema**

The MongoDB database includes the following collections:

- __Users:__ Stores user details and authentication credentials
- __Hotel__: Contains details of available travel packages
- __Bookings__: Tracks user bookings
- __Reviews:__ Manages user-generated reviews
- __Roles:__ Align users to different functionality of system
- __Rooms:__ Store rooms, outside of Hotel
- __City:__ Store cities, where hotels located

Indexing strategies include indexing user emails for authentication efficiency and indexing travel package categories for faster search queries.

**Textual Representation of Relationships**

1. **User**
    - User has many Roles (Many-to-Many)
    - User has many Bookings (One-to-Many)
    - User has many Reviews (One-to-Many)
2. **Role**
    - Role has many Users (Many-to-Many)
3. **Booking**
    - Booking belongs to User (Many-to-One)
    - Booking belongs to Hotel (Many-to-One)
    - Booking belongs to Room (Many-to-One)
4. **Room**
    - Room belongs to Hotel (Many-to-One)
    - Room has many Bookings (One-to-Many)
5. **Hotel**
    - Hotel has many Rooms (One-to-Many)
    - Hotel has many Bookings (One-to-Many)
    - Hotel has many Reviews (One-to-Many)
    - Hotel belongs to City (Many-to-One)
6. **Review**
    - Review belongs to User (Many-to-One)
    - Review belongs to Hotel (Many-to-One)
7. **City**
    - City has many Hotels (One-to-Many)

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Installation**

**Prerequisites**

Make sure you have the following installed:

- Node.js
- MongoDB
- Git

**Steps**

1. **Clone the repository:**

git clone <https://github.com/Fiteropp/MERN-Travel-Project.git>

1. **Navigate to the project folder:**

cd MERN-Travel-Project

1. **Install dependencies for both client and server:**
    - **Client:**

cd client/react

npm install

- - **Server:**

cd ../../server

npm install

1. **Configure the environment variables:**

Create a .env file in the server directory. Add the following variables:

MONGO_URI=your_mongodb_connection_string

PORT=8080

JWT_SECRET=your_jwt_secret

1. **Start the development servers:**
    - **Backend:**

cd server

npm run start

- - **Frontend:**

cd client

npm run dev

1. **Open your browser and visit:**

<http://localhost:5173>

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Folder Structure**

MERN-Travel-Project/

│

├── client/ # Frontend code (built with Vite)

│ ├── public/ # Static files

│ ├── src/ # Source files

│ │ ├── assets/ # Images, icons, and other static assets

│ │ ├── components/ # Reusable React components

│ │ ├── pages/ # Page components for different routes

│ │ ├── context/ # React context for state management

│ │ ├── styles/ # CSS or SCSS files

│ │ ├── utils/ # Helper functions

│ │ ├── App.jsx # Main application component

│ │ ├── main.jsx # Entry point for Vite

│ └── vite.config.js # Vite configuration

│

├── server/ # Backend code

│ ├── config/ # Configuration files (e.g., database connection)

│ ├── controllers/ # Request handler functions

│ ├── middleware/ # Middleware for authentication, validation, etc.

│ ├── models/ # Mongoose models for MongoDB collections

│ ├── routes/ # Express route handlers

│ ├── utils/ # Utility functions

│ ├── server.js # Main server setup

│ └── .env # Environment variables (not included in version control)

│

├── README.md # Project documentation

├── package.json # Dependency management

└── .gitignore # Files and directories to ignore in Git

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Usage**

• Browse Destinations: Explore exciting travel packages.

• Book Trips: Sign in to reserve your favorite destinations.

• Admin Features (if applicable): Manage destinations and user accounts.

\___\___\___\___\___\___\___\___\___\___\___\___\____

**API Endpoints**

**Backend endpoints**

**adminRoute.js**

- **List all users**
  - GET /api/admin/listallusers
  - Middleware: authJwt.verifyToken, authJwt.isAdmin
  - Controller: controller.listAllUsers
- **Get User By ID**
  - GET /api/admin/getuser/:userid
  - Middleware: authJwt.verifyToken, authJwt.isAdmin
  - Controller: controller.getUserDataById
- **Edit User Data By ID**
  - POST /api/admin/edituserrole/:userid
  - Middleware: authJwt.verifyToken, authJwt.isAdmin
  - Controller: controller.editUserRole
- **Add Moderator By ID**
  - POST /api/admin/addmoderator/:hotelid/:modid
  - Middleware: authJwt.verifyToken, authJwt.isAdmin
  - Controller: controller.addModToHotel

**roomsRoute.js**

- **Create Room**
  - POST /api/createroom/:hotelid
  - Middleware: authJwt.verifyToken, authJwt.checkModeratorOrAdmin
  - Controller: createRoom
- **Update Room**
  - PUT /api/updateroom/:id
  - Middleware: authJwt.verifyToken, authJwt.checkModeratorOrAdmin
  - Controller: updateRoom
- **Delete Room**
  - DELETE /api/deleteroom/:id/:hotelid
  - Middleware: authJwt.verifyToken, authJwt.checkModeratorOrAdmin
  - Controller: deleteRoom
- **Get Room**
  - GET /api/getroom/:id
  - Controller: getRoom
- **Get All Rooms**
  - GET /api/getrooms
  - Controller: getRooms
- **Get Rooms By Hotel**
  - GET /api/getroomsbyhotel/:hotelid
  - Controller: getRoomsByHotel

**hotelsRoute.js**

- **Create Hotel**
  - POST /api/createhotel
  - Middleware: authJwt.verifyToken, authJwt.checkModeratorOrAdmin
  - Controller: createHotel
- **Update Hotel**
  - PUT /api/updatehotel/:id
  - Middleware: authJwt.verifyToken, authJwt.checkModeratorOrAdmin
  - Controller: updateHotel
- **Delete Hotel**
  - DELETE /api/deletehotel/:id
  - Middleware: authJwt.verifyToken, authJwt.checkModeratorOrAdmin
  - Controller: deleteHotel
- **Get Hotel**
  - GET /api/findhotel/:id
  - Controller: getHotel
- **Get Assigned Hotels**
  - GET /api/getassignedhotels
  - Middleware: authJwt.verifyToken
  - Controller: getAssignedHotels
- **Search Hotels**
  - GET /api/searchhotels
  - Controller: getAllSearchHotels
- **Get All Hotels**
  - GET /api/getallhotels
  - Controller: getAllHotels

**bookingRoute.js**

- **Create Booking**
  - POST /api/bookings
  - Middleware: authJwt.verifyToken
  - Controller: createBooking
- **Get Booking**
  - GET /api/bookings
  - Middleware: authJwt.verifyToken
  - Controller: getBooking
- **Update Booking**
  - PUT /api/bookings/:bookingid
  - Middleware: authJwt.verifyToken
  - Controller: updateBooking
- **Delete Booking**
  - DELETE /api/delbooking/:bookingid
  - Middleware: authJwt.verifyToken
  - Controller: deleteBooking
- **Create Payment Intent**
  - POST /api/createPaymentIntent
  - Middleware: authJwt.verifyToken
  - Controller: createPaymentIntent
- **Confirm Payment**
  - PATCH /api/confirmPayment/
  - Middleware: authJwt.verifyToken
  - Controller: confirmPayment

**authRoute.js**

- **Sign Up**
  - POST /api/auth/signup
  - Middleware: VerifySignUp.checkDuplicateEmail, VerifySignUp.checkRolesExisted
  - Controller: controller.signup
- **Sign In**
  - POST /api/auth/signin
  - Controller: controller.signin
- **Log Out**
  - POST /api/auth/logout
  - Controller: controller.logout
- **Get User Data**
  - GET /api/auth/getuserdata
  - Middleware: authJwt.verifyToken
  - Controller: controller.getUserData
- **Edit User Data**
  - PUT /api/auth/edituserdata
  - Middleware: authJwt.verifyToken
  - Controller: controller.updateUserData

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Frontend Endpoints**

**App.jsx**

- **Main Application Component**
  - **Wraps the application with context providers: UserProvider, MenuProvider, AlertProvider**
  - **Includes main components: Navigation, MobileMenu, Outlet, Footer**

**main.jsx**

- **Main Entry Point**
  - **Sets up the router using createBrowserRouter and createRoutesFromElements**
  - **Defines routes for the application:**
    - **/ - HomePage**
    - **/login - LoginForm**
    - **/signup - SignupForm**
    - **/hotel/:id - HotelDetails**
    - **/discover - HotelSearch**
    - **/booking-form/:id - BookingForm**
    - **/our-team - OurTeam**
    - **/contact - Contacts**
    - **Protected routes generated by generateProtectedRoutes**

**ProtectedRoute.jsx**

- **Protected Route Component**
  - **Checks if the user is authenticated and has the required roles**
  - **Redirects to /login if not authenticated**
  - **Redirects to / if the user does not have the required roles**
  - **Renders the Outlet component if the user is authorized**

**GenerateProtectedRoutes.jsx**

- **Generate Protected Routes**
  - **Defines role-based routes:**
    - **/userprofile - UserDash (roles: user)**
    - **/moderator - ModDash (roles: moderator, admin)**
    - **/admindash - AdminDash (roles: admin)**
  - **Uses ProtectedRoute to wrap each role-based route**

\___\___\___\___\___\___\___\___\___\___\___\___\____

**Deployment**

**Steps to Deploy**

- Deploy Backend on Render:
- Push backend code to GitHub
- Connect Render to GitHub
- Set environment variables in Render
- Deploy the backend service

**Deploy Frontend on Render:**

- Push frontend code to GitHub
- Connect Render to GitHub
- Deploy the frontend service

**Configure MongoDB Atlas:**

- Create a database cluster
- Whitelist IP addresses
- Connect using MONGO_URI
