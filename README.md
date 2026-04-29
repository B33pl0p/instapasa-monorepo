# Instapasa

Instapasa is an Instagram-first ecommerce platform that helps sellers turn Instagram DMs into a structured buying experience.

It allows businesses and individual sellers to manage conversations, showcase products, handle orders, and automate replies using AI — all from a single system.

---

## What the Product Does

Instapasa transforms Instagram messaging into a simple commerce workflow.

Sellers can:

- Connect their Instagram Business account
- Receive and manage customer messages in a dashboard
- Automatically reply to buyers using AI
- Pause AI and manually take over conversations when needed
- Show products, categories, and pricing inside chat
- Manage orders, buyers, and business data
- Track activity and basic analytics

From the buyer side, everything happens inside Instagram DMs — no need to visit external websites.

---

## Core Features

### Instagram Integration

- Connect Instagram through Meta OAuth
- Sync conversations and messages
- Receive real-time events through webhooks
- Send replies directly from the system

---

### AI Chat Assistant

- Automatically detects buyer intent
- Replies to common queries (product info, pricing, availability)
- Can guide users through a buying flow
- Supports pause and resume for human takeover

---

### Conversation Management

- View all conversations in one place
- Open individual chats and reply manually
- Mark conversations that need attention
- Switch between AI mode and manual mode

---

### Product Management

- Create and manage products
- Add images, variants, and stock details
- Organize products into categories
- Display products inside chat conversations

---

### Order System

- Create quick orders directly from chats
- Track order status
- Manage buyers and their purchase history

---

### Buyer Management

- View buyer profiles
- Track interactions and orders
- Add notes or tags for better handling

---

### Seller Dashboard

Instapasa provides a web dashboard where sellers can:

- Manage conversations
- Handle products and inventory
- Process orders
- View buyer data
- Configure business settings

---

## How It Works

1. Seller connects Instagram account  
2. System subscribes to Instagram webhooks  
3. A buyer sends a message on Instagram  
4. The message is received and stored  
5. AI responds automatically (if enabled)  
6. Seller can step in anytime and reply manually  
7. Orders and product interactions happen directly in chat  

---

## Technology Overview

Instapasa is built using a modern full-stack setup:

- Backend APIs and services for business logic and integrations  
- Frontend dashboard for sellers  
- MongoDB for data storage  
- AI integration for intent detection and responses  
- Cloud storage for images  
- Docker for deployment  

---

## AI Handover System

Each conversation supports flexible control:

- AI Active → automatic replies are sent  
- AI Paused → messages are stored, seller replies manually  
- Needs Attention → flagged for review  

This ensures automation without losing human control.

---

## Development and Testing Note

The system integrates with Meta APIs for Instagram messaging.

Until the app is fully reviewed and approved by Meta:

- Some Instagram features may not work for real users  
- Webhook delivery and messaging may be restricted  
- Full testing requires proper app permissions and configuration  

Development can still continue on:

- Dashboard features  
- Product and order systems  
- API logic  
- AI behavior  

---

## Environment Setup (Summary)

The system requires configuration for:

- Database connection  
- Meta app credentials  
- AI API keys  
- Storage service credentials  
- Authentication secrets  

Sensitive data should always be kept in environment variables and never committed.

---

## Deployment

Instapasa can be run locally or using containers.

Typical setup includes:

- Running backend services  
- Running the frontend dashboard  
- Connecting to database and external APIs  
- Using Docker for consistent environments  

---

## Product Goal

The goal of Instapasa is to simplify Instagram selling by:

- Reducing manual reply workload  
- Structuring conversations into transactions  
- Helping small sellers operate like ecommerce platforms  
- Keeping the entire buying experience inside Instagram  
