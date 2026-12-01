# College Technical Fest Management System

A web-based platform for planning, organizing, and managing a college
technical fest. The system brings event information, student
registrations, team participation, schedules, and organizer activities
into one place.

> **Project note:** This README uses a typical MERN-stack structure
> (MongoDB, Express.js, React, and Node.js) as a starting point. Update
> the stack, commands, routes, and schema to match the implementation
> your team actually builds. Do not claim a feature is complete until it
> has been implemented and tested.

## Table of Contents

-   [Project Overview](#project-overview)
-   [Objectives](#objectives)
-   [User Roles](#user-roles)
-   [Main Modules and Activities](#main-modules-and-activities)
-   [Technology Stack](#technology-stack)
-   [Project Workflow](#project-workflow)
-   [Suggested Folder Structure](#suggested-folder-structure)
-   [Database Design](#database-design)
-   [Suggested API Routes](#suggested-api-routes)
-   [Installation and Setup](#installation-and-setup)
-   [Environment Variables](#environment-variables)
-   [Team Tasks](#team-tasks)
-   [Testing Checklist](#testing-checklist)
-   [Future Enhancements](#future-enhancements)
-   [Contributing](#contributing)

## Project Overview

The **College Technical Fest Management System** is designed to make the
preparation and execution of a college technical fest easier. Students
can explore events and register, while organizers can manage events,
participants, schedules, and announcements from a central platform.

The website can serve as the main information point before and during
the fest. It reduces manual work such as maintaining registration
spreadsheets, sharing schedule updates individually, and tracking
participant details separately.

## Objectives

-   Provide a single website for all fest-related information.
-   Display event descriptions, rules, dates, venues, and coordinators.
-   Allow students to register for individual or team events.
-   Help organizers manage events and registrations.
-   Publish announcements and schedule updates.
-   Maintain participant and event records in a database.
-   Provide an admin dashboard for monitoring fest activities.

## User Roles

  -----------------------------------------------------------------------
  Role                                Responsibilities
  ----------------------------------- -----------------------------------
  Student / Participant               View events, register, manage their
                                      profile, and check announcements.

  Event Coordinator                   View registrations for assigned
                                      events and manage event-related
                                      information, if permitted.

  Admin / Organizing Team             Create and update events, manage
                                      users and registrations, publish
                                      announcements, and monitor the
                                      fest.
  -----------------------------------------------------------------------

Role-based access should be enforced on the backend, not only by hiding
buttons in the frontend.

## Main Modules and Activities

### 1. Home Page

-   Show the fest name, theme, dates, and venue.
-   Display a short introduction and important highlights.
-   Provide navigation to events, schedule, registration, and contact
    information.

### 2. Event Management

-   Add, view, edit, and remove events (admin).
-   Display event title, description, category, rules, date, time,
    venue, and registration deadline.
-   Show individual or team participation requirements.
-   Display event status such as upcoming, registration open, or
    completed.

### 3. Student Registration

-   Allow students to create an account and sign in.
-   Collect required participant details.
-   Allow students to register for available events.
-   Prevent duplicate registrations for the same participant and event.
-   Show registration status in the student dashboard.

### 4. Team Registration

-   Support team-based events.
-   Store a team name, team leader, and member details.
-   Validate the minimum and maximum team size.
-   Associate the team registration with the selected event.

### 5. Schedule

-   Display the event timetable by date and time.
-   Include venue and event coordinator details.
-   Make schedule changes visible to participants.

### 6. Announcements

-   Allow admins to publish fest announcements.
-   Display the latest updates on the website.
-   Include the publication date and, where useful, the related event.

### 7. Admin Dashboard

-   View total events, users, and registrations.
-   Manage event information and registration records.
-   Publish announcements.
-   Export participant lists if this feature is implemented.

### 8. Contact and Help

-   Display organizing committee contact details.
-   Provide a way to report registration or event-related issues.

## Technology Stack

Suggested stack (change this section to match your team's choices):

  -----------------------------------------------------------------------
  Layer                   Suggested Technology    Purpose
  ----------------------- ----------------------- -----------------------
  Frontend                React.js                User interface and
                                                  pages

  Styling                 CSS / Tailwind CSS /    Responsive design
                          Bootstrap               

  Backend                 Node.js and Express.js  REST API and business
                                                  logic

  Database                MongoDB                 Store users, events,
                                                  teams, and
                                                  registrations

  Authentication          JWT / session-based     Secure sign-in and
                          authentication          access

  API Testing             Postman                 Test backend endpoints

  Version Control         Git and GitHub          Team collaboration and
                                                  source control

  Deployment              Vercel (frontend) and   Publish the application
                          Render (backend), or    
                          another host            
  -----------------------------------------------------------------------

## Project Workflow

1.  **Requirement gathering:** identify users, fest requirements, event
    types, and registration rules.
2.  **Planning:** divide the work into frontend, backend, database,
    testing, and documentation.
3.  **UI/UX design:** prepare wireframes for the home page, event
    listing, registration, and dashboards.
4.  **Database design:** define collections, fields, and relationships.
5.  **Backend development:** implement authentication, event,
    registration, team, and announcement APIs.
6.  **Frontend development:** build responsive pages and connect them to
    the APIs.
7.  **Integration:** test complete user flows between frontend, backend,
    and database.
8.  **Testing:** validate forms, permissions, duplicate registrations,
    and error handling.
9.  **Deployment:** configure production environment variables and
    deploy.
10. **Maintenance:** fix bugs and update event information as required.

## Suggested Folder Structure

The following is an example structure for a MERN application. The exact
structure may change as the project grows.

``` text
college-technical-fest/
│
├── client/                         # React frontend
│   ├── public/
│   │   └── images/
│   ├── src/
│   │   ├── assets/                 # Images, icons, fonts
│   │   ├── components/             # Shared UI components
│   │   ├── pages/                  # Home, Events, Login, Dashboard, etc.
│   │   ├── layouts/                # Public and dashboard layouts
│   │   ├── context/                # Global state, if required
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── services/               # API calls
│   │   ├── utils/                  # Helper functions and validation
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
│
├── server/                         # Node.js + Express backend
│   ├── config/                     # Database and app configuration
│   ├── controllers/                # Request handlers
│   ├── middleware/                 # Authentication, authorization, errors
│   ├── models/                     # MongoDB/Mongoose models
│   ├── routes/                     # API route definitions
│   ├── services/                   # Business logic, if separated
│   ├── validators/                 # Request validation
│   ├── utils/                      # Shared backend helpers
│   ├── app.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
│
├── docs/                           # Diagrams, requirements, API notes
├── .gitignore
└── README.md
```

### Folder responsibilities

-   `components/`: reusable items such as Navbar, Footer, EventCard, and
    FormInput.
-   `pages/`: complete screens shown through routes.
-   `services/`: frontend functions that call backend APIs.
-   `controllers/`: receive requests and send responses.
-   `models/`: define database schemas.
-   `routes/`: connect API URLs to controller functions.
-   `middleware/`: verify authentication, user roles, and request
    errors.
-   `config/`: database connection and other configuration.

## Database Design

### Database

Suggested database: **MongoDB**.

MongoDB stores records as documents inside collections. With Mongoose,
each collection can have a schema that defines fields, data types,
validation, and indexes.

### Suggested collections

#### 1. `users`

Stores student, coordinator, and admin accounts.

  -----------------------------------------------------------------------
  Field                   Type                    Description
  ----------------------- ----------------------- -----------------------
  `_id`                   ObjectId                Unique user ID

  `name`                  String                  Full name

  `email`                 String                  Unique email address

  `passwordHash`          String                  Hashed password; never
                                                  store plain-text
                                                  passwords

  `phone`                 String                  Contact number, if
                                                  required

  `collegeId`             String                  Student
                                                  registration/college
                                                  ID, if required

  `role`                  String                  `student`,
                                                  `coordinator`, or
                                                  `admin`

  `createdAt`             Date                    Account creation time
  -----------------------------------------------------------------------

#### 2. `events`

Stores all fest events and competitions.

  Field                    Type         Description
  ------------------------ ------------ ------------------------------------
  `_id`                    ObjectId     Unique event ID
  `title`                  String       Event name
  `description`            String       Event details
  `category`               String       Technical, coding, robotics, etc.
  `rules`                  \[String\]   Event rules
  `eventDate`              Date         Event date and time
  `venue`                  String       Event location
  `registrationDeadline`   Date         Last date to register
  `participationType`      String       `individual` or `team`
  `minTeamSize`            Number       Minimum team size, when applicable
  `maxTeamSize`            Number       Maximum team size, when applicable
  `coordinatorId`          ObjectId     Reference to a user
  `status`                 String       Draft, open, closed, or completed
  `createdAt`              Date         Record creation time

#### 3. `registrations`

Connects participants or teams to events.

  Field              Type           Description
  ------------------ -------------- ----------------------------------------------
  `_id`              ObjectId       Unique registration ID
  `eventId`          ObjectId       Reference to `events`
  `participantIds`   \[ObjectId\]   References to `users`
  `teamName`         String         Team name, if applicable
  `teamLeaderId`     ObjectId       Team leader reference, if applicable
  `status`           String         Pending, confirmed, cancelled, or waitlisted
  `registeredAt`     Date           Registration time

**Important database rule:** create a unique compound index for the
event and participant combination where appropriate, so the same
participant cannot register twice for the same event. For team events,
validate membership and duplicate participation according to the fest
rules.

#### 4. `announcements`

Stores general or event-specific updates.

  Field           Type       Description
  --------------- ---------- --------------------------------
  `_id`           ObjectId   Unique announcement ID
  `title`         String     Announcement heading
  `message`       String     Announcement content
  `createdBy`     ObjectId   Admin/coordinator reference
  `eventId`       ObjectId   Optional related event
  `publishedAt`   Date       Publication date
  `isPublished`   Boolean    Whether it is visible to users

#### 5. `schedule` (optional)

Use this collection if the schedule needs to be managed separately from
event records.

  Field         Type       Description
  ------------- ---------- ------------------------
  `_id`         ObjectId   Unique schedule entry
  `eventId`     ObjectId   Related event
  `startTime`   Date       Start date and time
  `endTime`     Date       End date and time
  `venue`       String     Venue for this session

### Database relationships

``` text
User (1) ─────────── (Many) Registrations
Event (1) ────────── (Many) Registrations
Event (1) ────────── (Many) Schedule Entries
User (Coordinator) ─ (Many) Events
User (Admin) ─────── (Many) Announcements
```

`ObjectId` references connect related documents. For example,
`registrations.eventId` refers to an event document, while
`registrations.participantIds` refers to user documents.

### Database design recommendations

-   Add unique indexes to user email and other fields that must be
    unique.
-   Add indexes on `eventId`, `participantIds`, `eventDate`, and
    registration status where they support common queries.
-   Validate all incoming data on the server.
-   Hash passwords using a suitable password-hashing library.
-   Do not expose password hashes or private user information in API
    responses.
-   Use transactions or carefully designed validation for multi-document
    team registration operations.
-   Store dates consistently and display them in the fest's local time
    zone.

## Suggested API Routes

These are proposed REST API routes. Implement only the routes required
by your application.

  Method   Endpoint                     Access    Purpose
  -------- ---------------------------- --------- ------------------------------
  POST     `/api/auth/register`         Public    Create an account
  POST     `/api/auth/login`            Public    Sign in
  GET      `/api/events`                Public    List events
  GET      `/api/events/:id`            Public    View event details
  POST     `/api/events`                Admin     Create an event
  PUT      `/api/events/:id`            Admin     Update an event
  DELETE   `/api/events/:id`            Admin     Delete an event
  POST     `/api/registrations`         Student   Register for an event
  GET      `/api/registrations/my`      Student   View own registrations
  GET      `/api/admin/registrations`   Admin     View all registrations
  POST     `/api/announcements`         Admin     Publish an announcement
  GET      `/api/announcements`         Public    View published announcements

Example response for `GET /api/events`:

``` json
[
  {
    "_id": "EVENT_ID",
    "title": "Code Sprint",
    "category": "Coding",
    "venue": "Computer Lab 1",
    "participationType": "individual",
    "status": "open"
  }
]
```

## Installation and Setup

### Prerequisites

-   Node.js and npm
-   MongoDB local installation or MongoDB Atlas account
-   Git
-   Code editor such as VS Code
-   Postman (recommended for API testing)

### 1. Clone the repository

``` bash
git clone https://github.com/<your-username>/<repository-name>.git
cd college-technical-fest
```

### 2. Install backend dependencies

``` bash
cd server
npm install
```

### 3. Install frontend dependencies

``` bash
cd ../client
npm install
```

### 4. Configure environment variables

Create `.env` files using the examples below. Never commit real secrets
or production credentials.

### 5. Start the backend

From the `server/` directory:

``` bash
npm run dev
```

### 6. Start the frontend

From the `client/` directory:

``` bash
npm run dev
```

Open the local URL printed by the frontend development server. The exact
scripts and ports depend on your `package.json` files.

## Environment Variables

Example `server/.env.example`:

``` env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/college_fest
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```

Example `client/.env.example` (for Vite):

``` env
VITE_API_BASE_URL=http://localhost:5000/api
```

Use your hosting provider's environment-variable settings in production.
Add `.env` to `.gitignore`; commit only `.env.example` with placeholder
values.

## Team Tasks

Divide responsibilities based on team size and update the table as work
is assigned.

  -----------------------------------------------------------------------
  Work Area               Activities              Deliverable
  ----------------------- ----------------------- -----------------------
  Project planning        Gather requirements,    Requirement document
                          define scope, prepare   and task plan
                          timeline                

  UI/UX                   Design page layouts,    Wireframes / UI design
                          navigation, forms, and  
                          dashboard               

  Frontend                Build pages, reusable   Working user interface
                          components, form        
                          validation, responsive  
                          layout                  

  Backend                 Build APIs,             Working REST API
                          authentication, role    
                          permissions, and        
                          validation              

  Database                Design collections,     Database models
                          schemas, references,    
                          and indexes             

  Integration             Connect frontend to     Integrated application
                          APIs and handle         
                          loading/errors          

  Testing                 Test registration,      Test cases and bug list
                          event management,       
                          permissions, and edge   
                          cases                   

  Documentation           Maintain README, setup  Project documentation
                          guide, API notes, and   
                          screenshots             

  Deployment              Configure hosting,      Deployed website
                          environment variables,  
                          and production build    
  -----------------------------------------------------------------------

### Suggested development milestones

-   [ ] Finalize requirements and feature list.
-   [ ] Prepare wireframes and database design.
-   [ ] Set up GitHub repository and project folders.
-   [ ] Build authentication and user roles.
-   [ ] Build event listing and event details.
-   [ ] Build individual/team registration.
-   [ ] Build admin event and registration management.
-   [ ] Add schedule and announcements.
-   [ ] Integrate frontend and backend.
-   [ ] Test all main workflows.
-   [ ] Deploy and update this README with the live URL.

## Testing Checklist

-   [ ] A user can register and sign in.
-   [ ] Invalid form data displays useful validation messages.
-   [ ] Passwords are never stored as plain text.
-   [ ] Public users cannot access admin-only APIs.
-   [ ] Students can view available events.
-   [ ] Registration is blocked after the deadline or when registration
    is closed.
-   [ ] Duplicate registrations are prevented.
-   [ ] Team size and member rules are validated.
-   [ ] Admins can create and update events.
-   [ ] Announcements display correctly.
-   [ ] The website works on mobile and desktop screens.
-   [ ] API errors are handled without crashing the application.

## Future Enhancements

-   QR-code based participant check-in.
-   Email confirmation after successful registration.
-   Event attendance tracking.
-   Certificate generation and download.
-   Payment integration for paid events, if required.
-   Search, filters, and event category sorting.
-   Registration analytics and CSV export.
-   Live event updates and notifications.

## Contributing

1.  Create a new branch for your task.
2.  Make focused changes and test them locally.
3.  Commit with a clear message.
4.  Push your branch to GitHub.
5.  Open a Pull Request and request a teammate's review.

Example:

``` bash
git checkout -b feature/event-registration
git add .
git commit -m "Add event registration"
git push origin feature/event-registration
```

## Project Information

-   **Project:** College Technical Fest Management System
-   **Type:** College Team Project
-   **Repository:** Add your GitHub repository URL
-   **Team Members:** Add team member names and responsibilities
-   **Mentor / Faculty:** Add faculty mentor name, if applicable
-   **Live Website:** Add deployment URL when available

------------------------------------------------------------------------

Made as a collaborative college project. Update this documentation as
the implementation changes.
