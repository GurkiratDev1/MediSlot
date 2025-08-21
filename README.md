# MediSlot - Doctor Appointment Web App

**MediSlot** is a **full-stack doctor appointment platform** designed to **simplify healthcare access** for patients while giving doctors and admins the tools they need to manage appointments, payments, and profiles efficiently.

Built on the **MERN stack** (MongoDB, Express.js, React.js, Node.js), MediSlot integrates **Stripe and Razorpay** for seamless payments, with **role-based logins** for **Patients, Doctors, and Admins**.

---

## ⚙️ Tech Stack

* **Frontend:** React.js
* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Payments:** Stripe, Razorpay
* **Auth:** JSON Web Token (JWT)

---

## 🚀 Features at a Glance

### 🩺 Patient

* Sign up / log in and **book appointments**
* View, cancel, or reschedule appointments
* Pay securely via Stripe, Razorpay, or cash
* Manage profile: name, email, address, gender, birthday, profile picture

### 👨‍⚕️ Doctor

* Log in and manage appointments
* Dashboard: earnings, patient count, latest bookings
* Update availability, fees, profile details
* View appointment details (payment status, patient info)

### 🛡️ Admin

* Create/manage doctor profiles
* Analytics dashboard: total doctors, patients, appointments, recent bookings
* Manage appointments: cancel or mark as completed
* Add/edit/delete doctor profiles

---

## 🏠 Core Pages

### Home Page

* Search doctors by specialty
* View top doctors
* About Us, Privacy Policy, Delivery Info, Contact Us sections

### All Doctors Page

* Filter doctors by specialty
* Click doctor card to book

### About Page

* MediSlot’s mission and why choose us (Efficiency, Convenience, Personalization)

### Contact Page

* Office contact info
* Career inquiries

### Doctor Appointment Page

* Doctor’s profile, experience, availability
* Book appointment with payment options
* Related doctors section
* Requires login before booking

### User Profile

* View/edit personal information
* Upload profile photo
* View past/upcoming appointments
* Logout

---

## 💳 Payments

Supports:

* Stripe
* Razorpay
* Cash

All payments are processed securely, ensuring a seamless booking experience.

---

## 🗄️ Admin Panel Highlights

* Dashboard: stats on doctors, appointments, patients
* Add new doctors with images, specialty, experience, and fees
* Manage all appointments (cancel, mark as complete)

---

## 📈 Doctor Dashboard

* View earnings from completed appointments
* Manage patient appointments
* Update availability and profile details

---

## 🌱 Local Setup

Clone, install, and run locally in minutes:

```bash
git clone https://github.com/your-username/MediSlot.git
cd MediSlot
npm install
cd client
npm install
```

### Create `.env` in root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
STRIPE_API_KEY=your_stripe_api_key
RAZORPAY_API_KEY=your_razorpay_api_key
```

### Run the project:

```bash
npm run dev
```

---

## 📂 Folder Structure

```plaintext
MediSlot/
├── client/          # React Frontend
├── server/          # Express Backend
├── models/          # Mongo Schemas
├── controllers/     # API Controllers
├── routes/          # API Routes
├── middleware/      # Auth, error handling
├── config/          # Configuration
├── utils/           # Helpers/utilities
├── public/          # Static assets
└── .env             # Environment variables
```

---

## 🤝 Contributing

Spotted an improvement? Want to add a feature? Fork, commit, and open a PR. Contributions are always welcome.

---

## 🌟 Acknowledgements

Thanks to **MongoDB, Express, React, Node.js, Stripe, and Razorpay** for their excellent tools that power MediSlot.

---

## 👀 Why MediSlot?

Because even in 2025, **people still struggle to book doctor appointments efficiently**. MediSlot **bridges that gap** with a straightforward, scalable, and clean system, bringing **modern engineering to everyday healthcare** without making it unnecessarily complicated.



