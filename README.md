# Imagify

## Live Demo
[Click here to view the live demo]([https://imagify-shozab.vercel.app/](https://text-to-image-generator-frontend.onrender.com))

## Description

Imagify is a full-stack AI-powered SaaS web application that converts text prompts into high-quality images using the Clipdrop API. Built with the MERN stack, it features secure user authentication, a credit-based image generation system, and seamless payment integration for a scalable, user-friendly AI creativity platform.

## Features

- 🎨 AI-based image generation via Clipdrop API  
- 🔐 Secure JWT authentication (login/signup)  
- 💳 Credit-based image generation system with Razorpay payments  
- 📥 Direct image download functionality  
- ⚡ Responsive UI with React, Tailwind CSS, and Framer Motion  
- 🔧 Scalable backend using Node.js, Express.js, and MongoDB  

## Installation

### Clone Repository
```bash
git clone https://github.com/ayushbadola/AI-Text-to-Image-Generator-SaaS-Application.git
cd Imagemaker


---
### 📌 Server Setup
cd server
npm install

MONGODB_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
CLIPDROP_API=<your-clipdrop-api-key>
RAZORPAY_KEY_ID=<your-razorpay-key-id>
RAZORPAY_KEY_SECRET=<your-razorpay-key-secret>

npm run server

---

### 📌 Client Setup

cd ../client
npm install

VITE_BACKEND_URL=<your-backend-url>


---

### 📌 Commands Summary


| Folder  | Commands                        |
|---------|---------------------------------|
| Server  | `npm install`  `npm run server` |
| Client  | `npm install`  `npm run dev`    |

## Environment Variables

### Server
- `MONGODB_URI`: MongoDB connection string  
- `JWT_SECRET`: Secret key for JWT authentication  
- `CLIPDROP_API`: API key for Clipdrop  
- `RAZORPAY_KEY_ID`: Razorpay key ID  
- `RAZORPAY_KEY_SECRET`: Razorpay key secret  

### Client
- `VITE_BACKEND_URL`: URL for backend server
