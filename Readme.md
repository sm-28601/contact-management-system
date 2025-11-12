# Contact Management System (CMS)

A full-stack Contact Management System built with MERN stack (MongoDB, Express.js, React, Node.js).

## Features

- ✅ Create, Read, Update, and Delete (CRUD) contacts
- ✅ Search contacts by name, email, or phone number
- ✅ Unique email and phone number validation
- ✅ Date formatting for contact creation
- ✅ RESTful API architecture
- ✅ Material-UI frontend design
- ✅ Responsive design

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- CORS enabled
- dotenv for environment variables

### Frontend
- React 18
- Vite
- Material-UI (MUI)
- React Router DOM
- SweetAlert2

## Project Structure

```
cms/
├── Backend/
│   ├── config/
│   │   └── db.js              # Database configuration
│   ├── controllers/
│   │   └── Contact.controllers.js  # Contact business logic
│   ├── Models/
│   │   └── Contact.model.js   # Contact schema
│   ├── routes/
│   │   └── Contact.routes.js  # API routes
│   ├── .env                    # Environment variables
│   ├── .gitignore
│   ├── package.json
│   └── server.js              # Server entry point
├── Client/
│   └── Frontend/
│       ├── src/
│       ├── public/
│       ├── package.json
│       └── vite.config.js
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB installed and running
- npm or yarn package manager

### Backend Setup

1. Navigate to Backend directory:
```bash
cd Backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file with the following variables:
```env
mongourl=mongodb://localhost:27017/contact_management_system
PORT=5000
```

4. Start the backend server:
```bash
npm start
```

The server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to Frontend directory:
```bash
cd Client/Frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:5173` (default Vite port)

## API Endpoints

### Contacts

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/contacts` | Get all contacts |
| POST | `/api/contacts` | Create a new contact |
| PUT | `/api/contacts/:id` | Update a contact by ID |
| DELETE | `/api/contacts/:id` | Delete a contact by ID |
| GET | `/api/contacts/search?name=<query>` | Search contacts by name, email, or phone |

### Request Body Example (POST/PUT)

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phoneNumber": "1234567890",
  "code": "US"
}
```

## Contact Schema

- **firstName**: String (required)
- **lastName**: String (required)
- **phoneNumber**: String (required, unique)
- **email**: String (required, unique)
- **code**: String (required) - Country/area code
- **createDate**: Date (auto-generated, formatted as dd-mm-yyyy)

## Dependencies

### Backend Dependencies
- `express` - Web framework
- `mongoose` - MongoDB ODM
- `cors` - Cross-Origin Resource Sharing
- `dotenv` - Environment variables
- `nodemon` - Development auto-restart

### Frontend Dependencies
- `react` & `react-dom` - UI library
- `@mui/material` - Material-UI components
- `react-router-dom` - Routing
- `sweetalert2` - Beautiful alerts
- `vite` - Build tool

## Development

### Run Backend in Development Mode
```bash
cd Backend
npm start
```

### Run Frontend in Development Mode
```bash
cd Client/Frontend
npm run dev
```

### Build Frontend for Production
```bash
cd Client/Frontend
npm run build
```

## Notes

- Make sure MongoDB is running before starting the backend server
- The backend uses nodemon for auto-restart during development
- Email and phone number fields have unique constraints
- All dates are automatically formatted as dd-mm-yyyy

## Author

Sahil Maurya

## License

This project is for educational purposes.
