# Customer Management App - Backend API

A production-ready REST API built with **Next.js 16 (App Router)**, **TypeScript**, and **Mongoose/MongoDB Atlas** to power the Customer Management Flutter application.

---

## Features

- **RESTful Endpoints**: Full CRUD support for managing customers.
- **MongoDB Atlas Integration**: Schema-based data modeling using Mongoose.
- **Data Validation**: Strict server-side validation for required fields, phone numbers, and emails.
- **Cross-Origin Resource Sharing (CORS)**: Configured globally in `next.config.ts` to support cross-platform requests (Flutter, Web, Mobile).
- **SSL Workaround for Local Dev**: Built-in option to allow invalid SSL certificates locally to bypass enterprise antivirus/firewall inspection (fixes Windows SSL Alert 80).

---

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Database ORM**: Mongoose
- **Database**: MongoDB Atlas / Local MongoDB

---

## Getting Started

### 1. Prerequisites

Ensure you have [Node.js](https://nodejs.org/) installed (v18.x or newer recommended).

### 2. Environment Setup

Create a `.env.local` file in the root directory:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/?appName=<clusterName>
BYPASS_SSL=true
```

* `MONGODB_URI`: Your MongoDB connection string.
* `BYPASS_SSL`: Set to `true` if you encounter SSL/TLS handshake issues (SSL alert 80) on local development networks.

### 3. Installation

Install the project dependencies:

```bash
npm install
```

### 4. Running the Development Server

To start the server and allow connections from your physical mobile phone on the same Wi-Fi network, bind it to all interfaces (`0.0.0.0`):

```bash
npx next dev -H 0.0.0.0
```

The API will be accessible at:
- **Local**: `http://localhost:3000`
- **Local Network**: `http://<your-computer-ip>:3000` (e.g., `http://10.252.64.131:3000`)

---

## API Documentation

All request and response bodies use JSON.

### 1. Get All Customers
* **Endpoint**: `GET /api/customers`
* **Response (200 OK)**:
  ```json
  {
    "success": true,
    "count": 1,
    "data": [
      {
        "_id": "603fcdfa8f9d0c2394c8e65e",
        "name": "Jane Doe",
        "mobile": "+1234567890",
        "email": "jane@example.com",
        "company": "Acme Corp",
        "address": "123 Main St, New York, NY",
        "createdAt": "2026-06-14T10:00:00.000Z",
        "updatedAt": "2026-06-14T10:00:00.000Z"
      }
    ]
  }
  ```

### 2. Create a Customer
* **Endpoint**: `POST /api/customers`
* **Request Body**:
  ```json
  {
    "name": "John Doe",
    "mobile": "+9876543210",
    "email": "john@example.com",
    "company": "Tech Solutions",
    "address": "456 Tech Park, San Francisco, CA"
  }
  ```
* **Response (210 Created)**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "603fcdfa8f9d0c2394c8e65f",
      "name": "John Doe",
      "mobile": "+9876543210",
      "email": "john@example.com",
      "company": "Tech Solutions",
      "address": "456 Tech Park, San Francisco, CA",
      "createdAt": "2026-06-14T12:00:00.000Z",
      "updatedAt": "2026-06-14T12:00:00.000Z"
    }
  }
  ```

### 3. Get Single Customer
* **Endpoint**: `GET /api/customers/[id]`
* **Response (200 OK)**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "603fcdfa8f9d0c2394c8e65f",
      "name": "John Doe",
      "mobile": "+9876543210",
      "email": "john@example.com",
      "company": "Tech Solutions",
      "address": "456 Tech Park, San Francisco, CA"
    }
  }
  ```

### 4. Update Customer
* **Endpoint**: `PUT /api/customers/[id]`
* **Request Body**: Any subset of fields you wish to update:
  ```json
  {
    "company": "Global Tech Corp",
    "email": "john.doe@globaltech.com"
  }
  ```
* **Response (200 OK)**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "603fcdfa8f9d0c2394c8e65f",
      "name": "John Doe",
      "mobile": "+9876543210",
      "email": "john.doe@globaltech.com",
      "company": "Global Tech Corp",
      "address": "456 Tech Park, San Francisco, CA"
    }
  }
  ```

### 5. Delete Customer
* **Endpoint**: `DELETE /api/customers/[id]`
* **Response (200 OK)**:
  ```json
  {
    "success": true,
    "message": "Customer deleted successfully"
  }
  ```

---

## Troubleshooting

### DNS / Connection Timeout (`querySrv ETIMEOUT`)
If your API throws a `querySrv ETIMEOUT` error when connecting to MongoDB Atlas, it is usually because the development machine's network interface changed or has DNS resolution issues with SRV records.
1. Try restarting the Next.js development server process so it loads the updated network DNS servers.
2. In corporate/firewall networks, try switching your DNS server to Google Public DNS (`8.8.8.8`) or Cloudflare DNS (`1.1.1.1`).
