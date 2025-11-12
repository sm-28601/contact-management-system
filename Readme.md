# Contact Management System - Backend API

A RESTful API for Contact Management System built with Node.js, Express.js, and MongoDB.

## Features

- ✅ Create, Read, Update, and Delete (CRUD) contacts
- ✅ Search contacts by name, email, or phone number
- ✅ Unique email and phone number validation
- ✅ Date formatting for contact creation
- ✅ RESTful API architecture
- ✅ CORS enabled for cross-origin requests

## Tech Stack

- Node.js
- Express.js
- MongoDB with Mongoose
- CORS
- dotenv for environment variables
- Nodemon for development

## Project Structure

```
contact-management-system/
├── Backend/
│   ├── config/
│   │   └── db.js                    # Database configuration
│   ├── controllers/
│   │   └── Contact.controllers.js  # Contact business logic
│   ├── Models/
│   │   └── Contact.model.js        # Contact schema
│   ├── routes/
│   │   └── Contact.routes.js       # API routes
│   ├── .env.example                 # Environment variables template
│   ├── .gitignore
│   ├── package.json
│   └── server.js                    # Server entry point
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB installed and running
- npm or yarn package manager

### Setup Instructions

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

- `express` - Web framework
- `mongoose` - MongoDB ODM
- `cors` - Cross-Origin Resource Sharing
- `dotenv` - Environment variables
- `nodemon` - Development auto-restart

## Development

### Run in Development Mode
```bash
cd Backend
npm start
```

The server will automatically restart on file changes using nodemon.

## Notes

- Make sure MongoDB is running before starting the backend server
- The backend uses nodemon for auto-restart during development
- Email and phone number fields have unique constraints
- All dates are automatically formatted as dd-mm-yyyy

## Author

Sahil Maurya

## License

This project is for educational purposes.
