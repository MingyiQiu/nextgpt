# 💬 NextGPT

A full-stack AI SaaS platform that provides AI-powered text conversations and image generation, featuring secure authentication, credit-based usage management, and integrated subscription payments.

# 🛠 Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-18181B?style=flat-square&logo=next.js&logoColor=8B5CF6)
![React](https://img.shields.io/badge/React-18181B?style=flat-square&logo=react&logoColor=8B5CF6)
![TypeScript](https://img.shields.io/badge/TypeScript-18181B?style=flat-square&logo=typescript&logoColor=8B5CF6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-18181B?style=flat-square&logo=tailwindcss&logoColor=8B5CF6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18181B?style=flat-square&logo=postgresql&logoColor=A78BFA)
![Prisma](https://img.shields.io/badge/Prisma-18181B?style=flat-square&logo=prisma&logoColor=A78BFA)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-18181B?style=flat-square&logo=googlegemini&logoColor=8B5CF6)
![Better Auth](https://img.shields.io/badge/Better_Auth-18181B?style=flat-square&logo=betterauth&logoColor=8B5CF6)
![Cloudinary](https://img.shields.io/badge/Cloudinary-18181B?style=flat-square&logo=cloudinary&logoColor=A78BFA)
![Stripe](https://img.shields.io/badge/Stripe-18181B?style=flat-square&logo=stripe&logoColor=8B5CF6)
![Upstash](https://img.shields.io/badge/Upstash-18181B?style=flat-square&logo=upstash&logoColor=A78BFA)
![Zustand](https://img.shields.io/badge/Zustand-18181B?style=flat-square&logo=zustand&logoColor=8B5CF6)

# ✨ Overview

NextGPT is a modern AI-powered SaaS application that allows users to interact with AI through text conversations and image generation.

Users can create an account, access AI-powered features, manage their usage credits, and purchase subscription plans through Stripe.

The platform is built with scalability, security, and a seamless user experience in mind.

# Authentication System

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

# AI Text Generation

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

# AI Image Generation

The AI image generation feature allows users to create images from text prompts using Image.io.

Users can:

- generate images from text prompts
- upload images through Cloudinary
- store and access generated images

The image generation system provides an intuitive experience for creating and managing AI-generated images.

![image-generation](/public/screenshots/image-generation.png)

<div align="center">

_AI image generation interface for creating images from text prompts._

</div>

# Pricing & Payments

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
