# Next Stop China Backend API

This is the backend API for the Next Stop China Education Consultancy platform, handling form submissions, email notifications, and data management.

## Features

- **Form Submissions**: Handle contact forms, application forms, and newsletter subscriptions
- **Email Notifications**: Send confirmation emails to users and notifications to admins using Brevo (SendinBlue)
- **MongoDB Integration**: Store form data with proper validation and indexing
- **Rate Limiting**: Protect against spam and abuse
- **Input Validation**: Comprehensive validation using express-validator
- **Security**: Helmet.js for security headers and CORS protection

## API Endpoints

### Form Submissions

#### POST /api/forms/contact
Submit a contact form inquiry.

**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "country": "United States",
  "program": "MBBS",
  "message": "I'm interested in studying medicine in China..."
}
```

**Response:**
```json
{
  "success": true,
  "message": "Contact form submitted successfully! We will get back to you within 24 hours.",
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "fullName": "John Doe",
    "email": "john@example.com"
  }
}
```

#### POST /api/forms/application
Submit an application form.

**Request Body:**
```json
{
  "personalInfo": {
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane@example.com",
    "phone": "+1234567890",
    "nationality": "Canadian",
    "dateOfBirth": "1995-01-01"
  },
  "academic": {
    "currentEducation": "High School Graduate",
    "institution": "ABC High School",
    "gpa": "3.8",
    "graduationYear": "2023",
    "fieldOfStudy": "Science"
  },
  "program": {
    "degreeLevel": "bachelors",
    "preferredProgram": "Computer Science",
    "preferredUniversity": "Tsinghua University",
    "startDate": "Fall 2024"
  },
  "documents": {
    "transcript": true,
    "passport": true,
    "languageTest": false,
    "recommendation": true
  },
  "additional": {
    "scholarshipInterest": "yes",
    "personalStatement": "I am passionate about...",
    "previousExperience": "I have experience in..."
  }
}
```

#### POST /api/forms/newsletter
Subscribe to newsletter.

**Request Body:**
```json
{
  "email": "subscriber@example.com",
  "source": "homepage"
}
```

#### POST /api/forms/newsletter/unsubscribe
Unsubscribe from newsletter.

**Request Body:**
```json
{
  "email": "subscriber@example.com"
}
```

### Utility Endpoints

#### GET /api/health
Health check endpoint.

**Response:**
```json
{
  "status": "OK",
  "timestamp": "2025-01-27T10:30:00.000Z",
  "environment": "development"
}
```

#### GET /api/email/test
Test email service configuration (development only).

## Environment Variables

Create a `.env` file in the backend directory with the following variables:

```env
# Database
MONGODB_URI=mongodb://localhost:27017/next-stop-china

# Server
PORT=5000
NODE_ENV=development

# Brevo Email Configuration
BREVO_API_KEY=your_brevo_api_key_here
ADMIN_EMAIL=admin@nextstopchina.com
FROM_EMAIL=noreply@nextstopchina.com

# Frontend URL
FRONTEND_URL=http://localhost:3000

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

## Installation

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

3. Start the development server:
```bash
npm run dev
```

4. Start the production server:
```bash
npm start
```

## Database Models

### ContactForm
- Personal information (name, email, phone, country)
- Message content and program interest
- Status tracking and admin notes
- Timestamps and client information

### ApplicationForm
- Comprehensive personal information
- Academic background and credentials
- Program preferences and university choices
- Document status tracking
- Additional information and statements

### NewsletterSubscription
- Email subscription management
- Source tracking and status
- Unsubscribe functionality
- Email delivery tracking

## Email Templates

The system includes professionally designed email templates for:

1. **Contact Form Confirmation**: Sent to users after submitting contact form
2. **Contact Form Admin Notification**: Sent to admin for new inquiries
3. **Application Confirmation**: Sent to users after submitting application
4. **Application Admin Notification**: Sent to admin for new applications
5. **Newsletter Welcome**: Sent to new newsletter subscribers

## Security Features

- **Rate Limiting**: Prevents spam and abuse
- **Input Validation**: Comprehensive validation for all inputs
- **CORS Protection**: Configurable CORS settings
- **Helmet.js**: Security headers
- **Error Handling**: Proper error handling and logging
- **IP Tracking**: Track client IP and user agent for security

## Error Handling

All endpoints include proper error handling with:
- Validation errors (400)
- Not found errors (404)
- Server errors (500)
- Detailed error messages in development
- Generic error messages in production

## Rate Limiting

Default rate limiting:
- 100 requests per 15 minutes per IP
- Configurable via environment variables

## Development

- Uses nodemon for auto-restart during development
- Comprehensive logging with morgan
- Error details in development mode
- Health check endpoint for monitoring

## Production Considerations

- Set NODE_ENV=production
- Use a proper MongoDB instance (MongoDB Atlas recommended)
- Set up proper logging and monitoring
- Configure reverse proxy (nginx) if needed
- Set up SSL certificates
- Monitor rate limiting and adjust as needed

