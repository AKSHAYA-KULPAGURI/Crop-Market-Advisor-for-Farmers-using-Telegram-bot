
# 🌾 Crop & Market Advisor for Farmers on Telegram

### One Telegram chat for crop health, weather forecasts, mandi prices, and farming guidance.

## 📌 Project Overview

The **Crop & Market Advisor for Farmers on Telegram** is an AI-powered agricultural assistance system designed to help farmers access important farming information through a single Telegram chatbot.

Farmers can interact with the assistant using text messages, crop photographs, voice notes, and shared locations. The system identifies their requirements, connects to relevant tools and data sources, and provides simple responses in their preferred language.

The project uses n8n for workflow automation, Google Gemini for AI capabilities, Supabase for data storage, and external APIs for weather and market information.

## 🎯 Problem Statement

Farmers often face difficulties in accessing reliable agricultural information.

Some common challenges include:

- Identifying crop diseases at an early stage.
- Understanding weather conditions before irrigation and spraying.
- Finding current mandi prices before selling agricultural products.
- Accessing reliable farming guidance in their preferred language.
- Getting expert assistance when crop problems are serious or unclear.

## 💡 Proposed Solution

The project provides four major agricultural assistance services.

### 🌱 1. Crop Health Diagnosis

- Analyses crop photographs using Google Gemini.
- Identifies possible crop diseases and visible symptoms.
- Retrieves relevant information from the agricultural knowledge base.
- Provides confidence information, possible causes, care suggestions, and prevention guidance.
- Recommends contacting agricultural experts or KVK for serious or unclear cases.

### 🌦️ 2. Weather Forecasting

- Retrieves weather forecasts using the Open-Meteo API.
- Uses the farmer's location to obtain relevant weather information.
- Generates farming advisories based on rainfall, temperature, and wind speed.
- Helps farmers make informed irrigation, spraying, and harvesting decisions.

### 📊 3. Market Price Advisor

- Retrieves mandi market prices through the data.gov.in Agmarknet dataset.
- Filters records based on commodity and location.
- Compares available market prices.
- Provides minimum, maximum, and modal prices along with source and date when available.

### 👨‍🌾 4. General Farming Assistant

- Answers questions about sowing, soil preparation, irrigation, fertilisers, pest management, and storage.
- Uses Google Gemini with information from the agricultural knowledge base.
- Provides simple and practical farming guidance.

## 🏗️ System Architecture

The project follows a modular architecture using n8n workflows.

### Overall Workflow

1. **Ask:** The farmer sends a text message, photograph, voice note, or location through Telegram.
2. **Understand:** The system identifies the input type, topic, crop, and location.
3. **Find Answer:** The AI Agent selects the appropriate workflow or tool.
4. **Reply:** The response is simplified and translated into the farmer's preferred language.
5. **Remember:** Farmer profiles, conversation history, and question-answer records are stored for future interactions.

## ⚙️ The Eight n8n Workflows

The project is organised into eight modular workflows.

| No. | Workflow | Purpose |
|---|---|---|
| 01 | Crop & Market Advisor | Main Telegram workflow and AI Agent routing |
| 02 | Farmer Database | Validates and saves farmer profiles |
| 03 | Conversation Memory | Stores messages and retrieves recent conversation history |
| 04 | Crop Health | Handles photo, voice, and text-based crop diagnosis |
| 05 | RAG Ingestion | Loads agricultural documents into the Supabase vector store |
| 06 | Weather Forecast | Retrieves forecasts and generates farming advisories |
| 07 | Market Price Advisor | Retrieves, filters, and compares mandi prices |
| 08 | Reply Builder | Simplifies, translates, delivers, and logs responses |


## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Telegram Bot API | Farmer communication interface |
| Google Gemini | AI chat, image analysis, transcription, and embeddings |
| Supabase | Database, vector store, and conversation data |
| Google Sheets | Knowledge-base source list and farmer-related records |
| Google Drive | Agricultural document storage |
| Open-Meteo API | Weather forecast information |
| data.gov.in / Agmarknet | Agricultural mandi market prices |


## 🧠 Knowledge Base and RAG

The project uses Retrieval-Augmented Generation (RAG) to support answers with stored agricultural information.

### Knowledge Ingestion Process

1. Identify active, not-yet-ingested document records from Google Sheets.
2. Retrieve agricultural PDF documents from Google Drive or URLs.
3. Extract text from the documents.
4. Split the extracted content into smaller chunks.
5. Generate embeddings using Gemini.
6. Store the embeddings in the Supabase vector store.
7. Retrieve relevant information when answering farmers' questions.

The ingestion process also handles broken document links, old chunks, and API rate limits through controlled batch processing.

## 🗄️ Farmer Database and Conversation Memory

The system maintains relevant farmer information to support personalised interactions and follow-up conversations.

### Information Stored

- Farmer name and Telegram ID.
- Village and location.
- Crop details.
- Preferred language.
- Alert preferences.
- Recent conversation history.
- Question, topic, and answer records.

Only necessary information should be stored, with appropriate protection for farmer data.

## 🌐 Communication and Language Features

The assistant is designed to support:

- Text-based questions.
- Crop photographs.
- Voice notes and voice transcription.
- Shared farmer locations.
- Telugu and Hindi, including mixed-language messages.
- Responses in the farmer's preferred language.

## 🛡️ Safety and Error Handling

The project follows important safety principles:

- **No invented data:** Weather forecasts and market prices must come from their respective data sources.
- **No unsupported chemical doses:** Chemical recommendations must be based on reliable information.
- **Preliminary diagnosis:** AI-generated crop disease suggestions are not confirmed diagnoses.
- **Expert escalation:** Serious or unclear crop problems should be referred to agricultural experts or KVK.
- **Pesticide safety:** Farmers should follow product labels and use appropriate protective equipment.
- **Unclear photographs:** Request a clearer crop photograph when necessary.
- **Missing location:** Ask the farmer for their location.
- **Unavailable market data:** Clearly inform farmers when matching price records are unavailable.
- **Service failure:** Provide a friendly error message instead of generating unsupported answers.

## 🚀 Future Enhancements

- Voice-based replies to farmers.
- Tracking crop problems through follow-up photographs.
- Feedback collection for every answer.
- Best market finder considering travel distance and transportation costs.
- Crop calendar reminders for sowing, fertiliser application, and harvesting.
- Government schemes and subsidy information.
- Weekly administrator reports about farmer questions and crop problems.

## 📚 Challenges and Learnings

During project development, we focused on addressing:

- API rate limits through controlled batch processing.
- Broken document links through error handling.
- AI model failures through backup model support.
- Unclear images and voice notes through input validation.
- Mixed-language communication through AI-based language understanding.
- Workflow complexity through modular n8n workflow design.

**Key Learning:** Dividing the system into independent workflows makes each capability easier to develop, test, maintain, and integrate.

## 📂 Repository Structure

```text
Crop-and-Market-Advisor-for-Farmers/
│
├── README.md
│
├── 8 Workflows/
│   └── Exported n8n workflow JSON files
│
├── Complete_workflow/
│   └── Main project workflow files
│
├── Screenshots/
│   └── Workflow and execution screenshots
│
├── Crop_Market_Advisor_Design_Document.docx
│
└── Workflow_Documentation_Crop_Mitra.docx

## ⚠️ Disclaimer

This assistant is intended to provide agricultural information and decision support. AI-based crop assessments are preliminary and should not replace professional agricultural diagnosis. Weather and market information depend on external sources and availability. Farmers should verify important decisions with official sources and qualified agricultural experts.

## 🙏 Acknowledgement

We sincerely thank **Innomatics Research Labs** and **Malla Reddy University** for their guidance, learning opportunities, and support throughout this project.

**Project Name:** Crop & Market Advisor for Farmers on Telegram

**Domain:** Generative AI | n8n Automation | Agriculture | RAG
