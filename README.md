 <div align="center">

# 🚀 WebGenix – AI Website Builder

### Turn Your Ideas Into Websites Using AI ⚡

<p>
  <img src="https://img.shields.io/badge/Full--Stack-MERN-00C853?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-OpenRouter-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Authentication-JWT-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Payments-Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
</p>

<p>
  <a href="https://github.com/Om861/Frigga-Software-Developer-Intern-project">
    <img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" />
  </a>
  <a href="ADD_YOUR_LIVE_DEMO_URL">
    <img src="https://img.shields.io/badge/Live-Demo-blue?style=for-the-badge&logo=render" />
  </a>
</p>

**An AI-powered platform for generating, editing, and managing websites through natural-language prompts.**

</div>

---

# 🌟 Overview

**WebGenix** is a full-stack AI-powered website builder developed using the MERN stack. It enables users to create websites by simply describing their requirements in natural language.

Instead of manually writing website code from scratch, users can provide a prompt, generate website code using an AI model, preview the generated website, and make further modifications through conversational instructions.

The platform combines AI-powered generation, authentication, project management, and subscription-based credit management into a single application.

### 🎯 What WebGenix Offers

- 🤖 AI-powered website generation.
- 💬 Prompt-based website editing.
- 🔐 Google authentication and JWT-based sessions.
- 📂 Website project management dashboard.
- 💳 Credit-based usage and Stripe payments.
- 🖥️ Website preview and editing workflow.
- 📱 Responsive user interface.

---

# ✨ Features

<table>
<tr>
<td width="50%">

### 🧠 AI-Powered Generation

- Generate websites from text prompts.
- OpenRouter API integration.
- Dynamic website code generation.
- Prompt-based website modifications.
- Conversational editing workflow.

</td>
<td width="50%">

### 🔐 Authentication and Security

- Google authentication using Firebase.
- JWT-based authentication.
- HTTP-only authentication cookies.
- Protected backend routes.
- User session verification.

</td>
</tr>

<tr>
<td width="50%">

### 📂 Project Management

- Personalized dashboard.
- Create website projects.
- Access saved projects.
- Manage generated websites.
- Website preview and editing.

</td>
<td width="50%">

### 💳 Credit and Payments

- Credit-based AI operations.
- Subscription plans.
- Stripe Checkout integration.
- Payment webhook integration.
- User credit management.

</td>
</tr>
</table>

---

# 🛠️ Technology Stack

<div align="center">

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Tailwind CSS |
| State Management | Redux Toolkit |
| Routing | React Router |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| AI Integration | OpenRouter API |
| Authentication | Firebase Authentication, JWT |
| Session Management | HTTP-only Cookies |
| Payment Gateway | Stripe |
| API Communication | Axios |
| Development | Git, GitHub, VS Code |
| Deployment | Render |

</div>

---

# 🏗️ Application Architecture

WebGenix follows a **client-server architecture** using the MERN stack. The frontend communicates with the backend through REST APIs, while the backend manages authentication, business logic, database operations, and external integrations.

### Architecture Diagram

```text
                    USER
                      |
                      v
              REACT FRONTEND
                      |
           +----------+----------+
           |                     |
           v                     v
       React Router         Redux Toolkit
           |                     |
           +----------+----------+
                      |
                      v
                 AXIOS API
                      |
                      v
              EXPRESS BACKEND
                      |
               JWT AUTH MIDDLEWARE
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       USER API    WEBSITE API  BILLING API
          |           |           |
          v           v           v
      CONTROLLERS  CONTROLLERS  CONTROLLERS
          |           |           |
          +-----------+-----------+
                      |
              +-------+-------+
              |               |
              v               v
           MONGODB       EXTERNAL SERVICES
                              |
                   +----------+----------+
                   |          |          |
                   v          v          v
                OPENROUTER FIREBASE   STRIPE
                   AI       AUTH     PAYMENTS
```

### Main Workflow

1. User opens the WebGenix application.
2. User authenticates using Google login.
3. Frontend communicates with backend REST APIs.
4. Backend verifies the JWT stored in the HTTP-only cookie.
5. User submits a prompt to generate a website.
6. Backend sends the generation request to OpenRouter.
7. Generated website code is processed and saved in MongoDB.
8. User can preview and modify the generated website.
9. Credit and subscription information is managed through the billing system.

---

# 📂 Project Structure

```text
Frigga-Software-Developer-Intern-project/
│
├── client/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── hooks/
│       ├── services/
│       ├── context/
│       ├── redux/
│       └── ...
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   └── index.js
│
├── docs/
│   └── screenshots/
│
├── .gitignore
└── README.md
```

---

# ⚙️ Installation and Setup

Follow these steps to run WebGenix locally.

### Prerequisites

Make sure you have installed:

- Node.js and npm.
- MongoDB Atlas account or MongoDB instance.
- Firebase project.
- OpenRouter API key.
- Stripe account for payment integration.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/Om861/Frigga-Software-Developer-Intern-project.git

cd Frigga-Software-Developer-Intern-project
```

### 2. Install Backend Dependencies

```bash
cd server
npm install
```

### 3. Install Frontend Dependencies

Open another terminal:

```bash
cd client
npm install
```

---

# 🔑 Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=8000

MONGODB_URL=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

OPENROUTER_API_KEY=your_openrouter_api_key

STRIPE_SECRET_KEY=your_stripe_secret_key

STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

FRONTEND_URL=http://localhost:5173
```

Configure the frontend environment variables and Firebase settings according to the application configuration.

**Important Security Practices**

- Never commit `.env` files.
- Never expose database credentials or API keys.
- Use environment variables for sensitive configuration.
- Keep `.env` files inside `.gitignore`.
- Share only placeholder values in documentation.

---

# ▶️ Run Locally

### Start the Backend

```bash
cd server
npm run dev
```

### Start the Frontend

Open a separate terminal:

```bash
cd client
npm run dev
```

Open the local frontend URL displayed by Vite in your browser.

---

# 🔐 Authentication System

WebGenix implements an authentication workflow using Firebase Authentication and JSON Web Tokens.

### Authentication Flow

1. User signs in through Google authentication.
2. Firebase handles the Google authentication flow.
3. Backend authentication logic generates a JWT.
4. JWT is stored in an HTTP-only cookie.
5. Protected API routes verify the JWT.
6. Authenticated user information is retrieved from MongoDB.

### Authentication Features

- Google authentication.
- JWT-based authentication.
- HTTP-only cookie storage.
- Protected backend routes.
- User session verification.

---

# 💳 Payment and Credit Management

Stripe is integrated to support subscription-based payments and credit management.

### Payment Workflow

1. User selects a subscription plan.
2. Frontend sends a checkout request.
3. Backend creates a Stripe Checkout session.
4. User completes payment through Stripe.
5. Stripe sends a webhook event to the backend.
6. Backend processes the payment event and updates user subscription and credits.

### Payment Features

- Stripe Checkout integration.
- Subscription plan management.
- Credit-based usage system.
- Payment webhook processing.
- User credit updates.

---

# 🤖 AI-Assisted Development Experience – Code0

Code0 was used during development as an AI-assisted engineering tool to understand the existing codebase, analyze application architecture, review backend APIs, and organize improvement tasks.

The objective was to use AI to support software engineering while maintaining an understanding of the existing implementation.

### Code0 Development Activities

#### 1. Application Understanding and Architecture Analysis

**Objective:** Understand the existing WebGenix application before making changes.

**Tasks performed using Code0:**
- Analyzed frontend and backend project structure.
- Reviewed API routes, controllers, and middleware.
- Examined MongoDB models and relationships.
- Studied the JWT authentication workflow.
- Reviewed OpenRouter AI integration.
- Analyzed Stripe payment and credit management workflows.
- Identified potential architectural improvements.

**Outcome:** Developed a better understanding of the application's architecture, data flow, and major components.

#### 2. Backend API Development and Improvement Planning

**Objective:** Review backend APIs and identify areas for improvement.

**Tasks performed using Code0:**
- Reviewed authentication middleware.
- Analyzed API request validation.
- Examined error-handling practices.
- Reviewed website generation and editing workflows.
- Analyzed billing and Stripe webhook logic.
- Prepared a structured backend improvement plan.

**Outcome:** Identified potential backend improvements and organized them into smaller development tasks.

#### 3. Authentication and Security Review

**Objective:** Understand and review the existing authentication implementation.

**Tasks performed using Code0:**
- Examined JWT verification.
- Reviewed HTTP-only cookie configuration.
- Analyzed protected API routes.
- Identified authentication edge cases.
- Reviewed error responses and validation opportunities.

**Outcome:** Improved understanding of authentication security and possible backend hardening measures.

#### 4. Database and Data Consistency Analysis

**Objective:** Review how application data is stored and updated.

**Tasks performed using Code0:**
- Examined MongoDB schemas.
- Reviewed user and website relationships.
- Analyzed credit management operations.
- Examined database update workflows.
- Identified potential data consistency issues.

**Outcome:** Better understanding of database operations and areas requiring additional validation.

#### 5. Testing and Verification Planning

**Objective:** Identify ways to validate backend changes and application workflows.

**Tasks performed using Code0:**
- Reviewed the existing testing setup.
- Identified files requiring syntax validation.
- Planned API contract reviews.
- Identified manual testing scenarios.
- Reviewed authentication, generation, editing, and payment workflows.

**Outcome:** Prepared a verification approach for evaluating backend changes.

### My Experience with Code0

Working with Code0 helped me understand how AI-assisted development can support practical software engineering.

Instead of blindly generating a new application, I used Code0 to analyze an existing full-stack project, understand its architecture, identify potential backend issues, and organize improvement tasks.

I also focused on reviewing AI-generated suggestions and understanding the code before considering any modifications.

This experience strengthened my understanding of:

- AI-assisted software development.
- Existing codebase analysis.
- Backend API architecture.
- Authentication and authorization.
- Database operations.
- Debugging and code review.
- Independent code validation.

> **Development transparency:** The activities above describe the Code0 analysis and planning work performed. Proposed improvements should only be described as implemented after the corresponding code changes and tests have actually been completed.

---

# 🧪 Testing and Validation

The following scenarios are intended for functional verification.

| Component | Test Scenario |
|---|---|
| Authentication | Google login and protected routes |
| User APIs | Retrieve authenticated user details |
| Website Generation | Generate a website using a prompt |
| Website Editing | Modify generated website through prompts |
| Database | Verify website and user data persistence |
| Credit System | Verify credit updates |
| Stripe | Verify checkout and webhook processing |
| Frontend | Verify navigation and responsive layouts |

Testing status should be updated only after each scenario has been executed and verified.

---

# 🚀 Deployment

The application is structured with separate frontend and backend components.

### Frontend
- React application.
- Vite build workflow.
- Hosted frontend deployment.

### Backend
- Node.js and Express server.
- MongoDB database connection.
- External API integrations.
- Environment-based configuration.

**Hosting platform:** Render

Add the actual live frontend and backend URLs after verifying that both deployments are accessible.

---

# 📈 Future Improvements

- Automated frontend and backend testing.
- Stronger API request validation.
- Improved error handling and logging.
- Enhanced AI-generated code validation.
- Additional website templates.
- Improved website customization.
- More robust deployment workflow.
- Performance optimization.
- Improved security and monitoring.

---

# 🎯 Key Learnings

Developing WebGenix provided practical experience with:

- Full-stack MERN application development.
- REST API design and integration.
- AI API integration using OpenRouter.
- JWT-based authentication.
- HTTP-only cookie-based sessions.
- MongoDB data modeling.
- Stripe payment integration.
- Credit-based application workflows.
- Frontend state management.
- Debugging and codebase analysis.
- AI-assisted development using Code0.
- Git and GitHub version control.

---

# 👨‍💻 Developer

<div align="center">

### Mohit Siddhant Patil

**Full-Stack Developer | AI and Data Science Engineering Student**

<a href="https://github.com/Om861">
  <img src="https://img.shields.io/badge/GitHub-Om861-black?style=for-the-badge&logo=github" />
</a>

---

### ❤️ Built with Passion and Powered by AI

**WebGenix – Turning Ideas Into Websites.**

</div>
