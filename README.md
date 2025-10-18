# -multi-college-event-system-
 Event management app with Razorpay payments and SMS integration 
This is a backend project for managing events across multiple colleges. It includes features for event creation, registration, attendance tracking, and payment integration using Razorpay.

## 🔧 Technologies Used
- Node.js
- Express.js
- Razorpay API (Test Mode)
- Postman (for API testing)

## 💳 Razorpay Integration
This backend includes a `/create-order` API that connects to Razorpay's test environment. It simulates payment order creation for event registration.

### Sample Request:
```json
POST /create-order
{
  "amount": 500
}
{
  "id": "order_ABC123xyz",
  "amount": 50000,
  "currency": "INR",
  "status": "created"
}
📦 Folder Structure
event-backend/
├── server.js
├── package.json
└── README.md
🚀 How to Run
npm install
node server.js


Server runs on http://localhost:3000
📬 Contact
For demo or testing purposes only. Built by Ashrutha.

  

