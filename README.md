# 💬 NextGPT

A full-stack AI SaaS platform that provides AI-powered text conversations and image generation, featuring secure authentication, credit-based usage management, and integrated subscription payments.

# 🛠 Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-F3F0FF?style=flat-square&logo=next.js&logoColor=7C3AED)
![React](https://img.shields.io/badge/React-F3F0FF?style=flat-square&logo=react&logoColor=7C3AED)
![TypeScript](https://img.shields.io/badge/TypeScript-F3F0FF?style=flat-square&logo=typescript&logoColor=7C3AED)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-F3F0FF?style=flat-square&logo=tailwindcss&logoColor=7C3AED)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-F3F0FF?style=flat-square&logo=postgresql&logoColor=7C3AED)
![Prisma](https://img.shields.io/badge/Prisma-F3F0FF?style=flat-square&logo=prisma&logoColor=7C3AED)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-F3F0FF?style=flat-square&logo=googlegemini&logoColor=7C3AED)
![Better Auth](https://img.shields.io/badge/Better_Auth-F3F0FF?style=flat-square&logo=betterauth&logoColor=7C3AED)
![Cloudinary](https://img.shields.io/badge/Cloudinary-F3F0FF?style=flat-square&logo=cloudinary&logoColor=7C3AED)
![Stripe](https://img.shields.io/badge/Stripe-F3F0FF?style=flat-square&logo=stripe&logoColor=7C3AED)
![Upstash](https://img.shields.io/badge/Upstash-F3F0FF?style=flat-square&logo=upstash&logoColor=7C3AED)

# ✨ Overview

NextGPT is a modern AI-powered SaaS application that allows users to interact with AI through text conversations and image generation.

Users can create an account, access AI-powered features, manage their usage credits, and purchase subscription plans through Stripe.

The platform is built with scalability, security, and a seamless user experience in mind.

# 🔐 Authentication System

The authentication system provides secure account management powered by Better Auth.

Users can:

- create a new account
- login securely
- maintain personalized AI conversations
- access their chat history

Authentication is integrated with the rest of the platform to provide personalized AI experiences and secure access to user-specific features.

![register](/public/screenshots/register.png)

<div align="center">

_User registration interface for creating a new account._

</div>

![login](/public/screenshots/login.png)

<div align="center">

_User login interface for secure account access._

</div>

# 📄 AI Text Generation

The AI text generation feature provides intelligent conversations powered by Google Gemini.

Users can:

- start new AI conversations
- interact with AI through a chat interface
- receive AI-generated responses
- access persistent conversation history

The chat system provides an interactive experience with persistent conversation storage, allowing users to continue previous conversations and manage their chat history.

![chat](/public/screenshots/text-generation.png)

<div align="center">

_AI chat interface for interacting with Google Gemini._

</div>

# 🎨 AI Image Generation

The AI image generation feature enables users to generate images from text prompts using ImageKit.

Users can:

- generate images from text prompts
- upload images through Cloudinary
- store and access generated images

The image generation system provides an intuitive experience for creating and managing AI-generated images.

![image-generation](/public/screenshots/image-generation.png)

<div align="center">

_AI image generation interface for creating images from text prompts._

</div>

# 💰 Pricing & Payments

The payment system provides flexible subscription plans and secure payment processing powered by Stripe.

Users can:

- explore available pricing plans
- purchase subscription plans through Stripe Checkout
- access additional credits after successful payments
- track their credit balance
- use credits for AI-powered features

Stripe webhooks securely handle payment events and synchronize payment statuses and user credits to ensure reliable transactions.

![pricing](/public/screenshots/pricing.png)

<div align="center">

_Pricing interface displaying available subscription plans._

</div>

![checkout](/public/screenshots/checkout.png)

<div align="center">

_Stripe Checkout page for purchasing credits with multiple payment methods and currency options._

</div>
