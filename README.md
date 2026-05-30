# AI WhatsApp Study Assistant

## Overview

The AI WhatsApp Study Assistant is an AI-powered automation system built using n8n, Twilio WhatsApp API, Groq AI, Google Sheets, Docker, and ngrok.

The system allows users to send study-related questions directly through WhatsApp and receive fast, intelligent AI-generated responses in real-time.

The workflow automatically receives user messages, processes the query using Groq AI, sends AI-generated responses back through WhatsApp, and stores conversation logs inside Google Sheets for analytics and tracking.

The entire system is fully automated using webhook-based workflow architecture in n8n, creating a scalable real-time AI communication pipeline.

### Example

**User:** "Explain recursion in C programming"

**AI Response:**

"Recursion is a programming technique where a function calls itself repeatedly until a base condition is met. It is commonly used for problems that can be divided into smaller subproblems."



## Features

1. AI-powered WhatsApp study assistant

2. Real-time AI response generation

3. Automated end-to-end message processing workflow

4. Intelligent query handling using Groq AI

5. WhatsApp-based conversational AI interface

6. Google Sheets analytics and conversation tracking

7. Fully automated webhook-driven architecture


Workflow 

User Message → Twilio Webhook → Message Processing → AI Query Routing → Groq AI Engine → Intelligent Response → WhatsApp Delivery → Google Sheets Logging


## Tech Stack

1. n8n – Workflow automation platform

2. Twilio WhatsApp API – Real-time WhatsApp integration

3. Groq AI API – High-speed AI inference engine

4. HTTP Request Node (n8n) – API communication and integrations

5. Webhook Trigger (n8n) – Event-driven workflow handling

6. Google Sheets API – Analytics and conversation logging

7. Docker – Containerized local deployment

8. ngrok – Secure public webhook tunneling



## Workflow

![Workflow Architecture](workflow.architecture.png)


## Demo

![Watch Demo](AI-Whatsapp-study-assistant-demo.mp4)


## Major Challenges Solved

1. Stabilized real-time WhatsApp communication using Twilio webhooks

2. Fixed AI response delays and failed API executions in dynamic workflows

3. Built reliable AI query routing and automation logic in n8n

4. Prevented duplicate webhook triggers and inconsistent executions

5. Improved Groq AI response quality and context understanding



## Use Cases

1. AI-powered WhatsApp educational assistant platform

2. Real-time AI student doubt-solving system

3. Conversational AI learning support chatbot

4. AI-driven academic automation workflow

5. Intelligent WhatsApp-based study assistant system

6. Scalable AI communication and automation platform



## Challenges Solved

1. Automated the complete AI-powered WhatsApp communication workflow

2. Reduced manual academic support using intelligent AI automation

3. Implemented scalable real-time educational assistance system

4. Enhanced AI response accuracy using workflow orchestration and prompt engineering

5. Enabled centralized conversation analytics and automated activity tracking



## Author

Developed by **Sathwik**
