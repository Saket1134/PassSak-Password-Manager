# 🔐 PassSak -- Password Manager

**PassSak** is a password management web application developed using the
MERN stack (MongoDB, Express.js, React.js and Node.js). It provides a
centralized platform for users to store, manage, view and retrieve their
website credentials.

The application provides a simple and user-friendly interface with
password visibility, clipboard functionality and credential management
operations.

------------------------------------------------------------------------

## 1. Features and Functionality

### Password Management

-   Add website credentials.
-   Store website URLs, usernames and passwords.
-   View saved credentials.
-   Edit existing credentials.
-   Delete saved credentials.
-   Display saved passwords in a structured table.

### Additional Functionality

-   Copy website URLs to clipboard.
-   Copy usernames to clipboard.
-   Copy passwords to clipboard.
-   Toggle password visibility.
-   Display success notifications after operations.
-   Simple and user-friendly interface.

### Database Management

-   MongoDB database integration.
-   Store password records in a structured collection.
-   Perform database operations using MongoDB.
-   Retrieve saved credentials from the database.

------------------------------------------------------------------------

## 2. Technologies Used

  Technology        Purpose
  ----------------- -----------------------------
  React.js          Frontend development
  Node.js           Backend runtime environment
  Express.js        Backend API development
  MongoDB           NoSQL database
  Mongoose          MongoDB object modeling
  JavaScript        Application functionality
  CSS               Frontend styling
  Vite              Frontend development server
  Git & GitHub      Version control
  MongoDB Compass   Database visualization
  Code0             AI-assisted development

------------------------------------------------------------------------

## 3. Application Architecture

PassSak follows a client-server architecture where the React frontend
communicates with the Node.js and Express backend, which manages
application data in MongoDB.

``` text
                  PassSak
                     |
             React Frontend
                     |
                HTTP Requests
                     |
              Express.js API
                     |
               Node.js Server
                     |
                  MongoDB
                     |
              Password Records
```

### Frontend

-   Developed using React.js.
-   Provides the password management interface.
-   Handles user interactions.
-   Displays saved credentials.
-   Supports adding, editing and deleting records.

### Backend

-   Developed using Node.js and Express.js.
-   Handles application requests.
-   Processes password management operations.
-   Communicates with MongoDB.
-   Returns appropriate API responses.

### Database

-   MongoDB stores website credentials.
-   MongoDB Compass is used to inspect database records.

------------------------------------------------------------------------

## 4. Project Structure

``` text
PassSak/
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── server.js
│   ├── package.json
│   └── ...
├── screenshots/
│   ├── dashboard.png
│   └── mongodb-database.png
├── .gitignore
└── README.md
```

*Adjust this structure to match the actual files in your repository.*

------------------------------------------------------------------------

## 5. Setup and Installation

### Prerequisites

-   Node.js
-   npm
-   MongoDB or MongoDB Atlas
-   Git
-   Visual Studio Code

### Step 1: Clone the Repository

``` bash
git clone https://github.com/Saket1134/PassSak-Password-Manager.git
cd PassSak-Password-Manager
```

### Step 2: Install Backend Dependencies

``` bash
cd backend
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory. Use the variable
names expected by your backend code. For example:

``` env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Add any other environment variables required by your implementation.
Never commit `.env` files, database credentials, JWT secrets or
encryption keys to GitHub.

### Step 4: Start the Backend

Run the start script defined in `backend/package.json`. For example:

``` bash
npm start
```

### Step 5: Install Frontend Dependencies

Open another terminal:

``` bash
cd frontend
npm install
```

### Step 6: Start the Frontend

``` bash
npm run dev
```

Open the local URL displayed by Vite, usually `http://localhost:5173`.

*Check the actual `package.json` scripts and backend configuration.
Update these commands and environment variable names if your project
uses different values.*

------------------------------------------------------------------------

## 6. Application Workflow

1.  Open the PassSak application in the browser.
2.  Enter the website URL.
3.  Enter the username.
4.  Enter the corresponding password.
5.  Click the **Save** button.
6.  The credential is saved in the MongoDB database.
7.  Saved credentials are displayed in the password dashboard.
8.  Use the copy functionality to copy website details, usernames or
    passwords.
9.  Edit or delete existing credentials using the action buttons.

------------------------------------------------------------------------

## 7. Screenshots and Demonstration

### Application Dashboard

The dashboard provides an interface to add, view, edit, delete and copy
saved website credentials.

![PassSak Application Dashboard](screenshots/dashboard.png)

### MongoDB Database Integration

MongoDB Compass displays the PassSak database and its password
collection containing the stored website credentials.

![PassSak MongoDB Database](screenshots/mongodb-database.png)

### Demonstration

GitHub Repository:\
https://github.com/Saket1134/PassSak-Password-Manager

Add a link to a short demonstration video here if available.

------------------------------------------------------------------------

## 8. AI Development Experience -- Code0

Code0, the VS Code AI development extension, is intended to support
AI-assisted development during the creation of PassSak.

Document the actual ways you used Code0, including the prompts you
entered, the suggestions it provided, the changes you accepted or
rejected, and how you independently verified the result.

Do not claim Code0 activities that you did not perform. Replace or edit
the examples below to accurately describe your development experience.

------------------------------------------------------------------------

## 9. Specific Code0 Development Activities

The following are suggested documentation headings. Complete them with
your actual Code0 prompts and outcomes.

### Activity 1: React Component Development

-   **Task:** Assistance with the password management dashboard and
    React component structure.
-   **Code0 prompt:** Add the actual prompt used.
-   **Independent verification:** Describe how you checked component
    rendering, button functionality and user interactions.
-   **Outcome:** Describe the change that was actually completed.

### Activity 2: Backend API Development

-   **Task:** Assistance with Express.js password management APIs and
    CRUD operations.
-   **Code0 prompt:** Add the actual prompt used.
-   **Independent verification:** Describe how you tested API requests
    and responses, for example with Postman.
-   **Outcome:** Describe the API functionality that was actually
    implemented.

### Activity 3: MongoDB Integration

-   **Task:** Assistance with MongoDB connection, Mongoose models or
    database operations.
-   **Code0 prompt:** Add the actual prompt used.
-   **Independent verification:** Describe how you checked saved records
    and database operations using MongoDB Compass.
-   **Outcome:** Describe the database integration that was actually
    completed.

### Activity 4: Debugging and Error Handling

-   **Task:** Assistance investigating an application error.
-   **Code0 prompt:** Add the actual prompt used.
-   **Independent verification:** Explain how you reproduced the issue
    and tested the proposed fix.
-   **Outcome:** Describe the bug fix that was actually verified.

### Activity 5: Code Review and Testing

-   **Task:** Assistance reviewing code or identifying test cases.
-   **Code0 prompt:** Add the actual prompt used.
-   **Independent verification:** Describe the tests you ran and their
    results.
-   **Outcome:** Describe the improvement that was actually made.

------------------------------------------------------------------------

## 10. Testing

Use the following test cases as a checklist. Record the actual result of
each test before submission.

  Test Case                 Expected Result
  ------------------------- --------------------------------
  Add website credentials   Credential saved successfully
  View saved credentials    Records displayed
  Copy website URL          URL copied
  Copy username             Username copied
  Copy password             Password copied
  Edit credentials          Existing record updated
  Delete credentials        Record deleted
  Empty form submission     Appropriate validation
  MongoDB connection        Database operations successful

API requests can be tested using Postman, and database records can be
verified using MongoDB Compass. Mention automated tests only if you have
implemented and run them.

------------------------------------------------------------------------

## 11. Security Notes and Future Enhancements

The supplied MongoDB screenshot appears to show password values in
plaintext. Do not describe stored credentials as encrypted unless
encryption has actually been implemented and verified. Use dummy
credentials in screenshots and demonstrations.

Possible future enhancements include:

-   User registration and login.
-   JWT-based authentication and authorization.
-   Encryption of stored website passwords using authenticated
    encryption such as AES-256-GCM.
-   Secure encryption-key management.
-   Password generator.
-   Password strength checker.
-   Search and category-based filtering.
-   Two-factor authentication.
-   Automated unit and integration testing.

A production password manager requires careful key management and
security review; hashing a password and encrypting recoverable vault
credentials are different operations.

------------------------------------------------------------------------

## 12. Developer Information

**Developer:** Saket Tejpal

**GitHub Profile:**\
https://github.com/Saket1134

**Project Repository:**\
https://github.com/Saket1134/PassSak-Password-Manager

------------------------------------------------------------------------

## Conclusion

PassSak demonstrates the development of a password management
application using the MERN stack. The project provides practical
experience in frontend development, backend API implementation, MongoDB
integration, debugging, testing and version control.

It demonstrates the process of developing a full-stack application to
address a practical problem using modern web development technologies.
