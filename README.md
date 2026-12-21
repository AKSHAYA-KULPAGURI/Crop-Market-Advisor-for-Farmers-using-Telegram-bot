# 🌾 Crop & Market Advisor for Farmers on Telegram

**One Telegram chat for crop health, weather forecasts, mandi prices, and farming guidance.**

An AI-powered agricultural assistant designed to help farmers get useful information through text messages, crop photos, voice notes, and shared locations in a simple and accessible way.

## 📌 Project Overview

Farmers often need to search different applications, government portals, and information sources to understand crop diseases, weather conditions, and market prices.

The **Crop & Market Advisor for Farmers on Telegram** aims to bring these services together in one Telegram chatbot.

The system uses n8n automation, Google Gemini, Supabase, and external agricultural data sources to understand farmers' requests, retrieve relevant information, and provide simple responses in their preferred language.

## 🎯 Problem Statement

Farmers face several challenges:

- Identifying crop diseases and understanding symptoms at an early stage.
- Getting weather information that helps with irrigation, spraying, and harvesting decisions.
- Finding current mandi prices before selling their crops.
- Accessing reliable agricultural guidance in their preferred language.
- Getting expert assistance when crop problems are serious or unclear.

## 💡 Proposed Solution

The project provides four main types of assistance:

### 1. 🌱 Crop Health Diagnosis
- Analyses crop photographs using Google Gemini.
- Identifies possible diseases and visible symptoms.
- Searches a crop knowledge base for relevant information.
- Provides confidence information, care suggestions, and prevention guidance.
- Recommends contacting a local agriculture officer or Krishi Vigyan Kendra (KVK) for serious or unclear cases.

### 2. 🌦️ Weather Forecasting
- Retrieves weather forecasts using the Open-Meteo API.
- Uses the farmer's location to obtain relevant weather information.
- Generates farming advisories for spraying, irrigation, and harvesting.
- Helps farmers consider rainfall, temperature, and wind conditions.

### 3. 📊 Market Price Advisor
- Retrieves mandi market prices through the data.gov.in Agmarknet dataset.
- Filters prices based on crop and location.
- Compares available market prices.
- Provides minimum, maximum, and modal price information with the relevant source and date when available.

### 4. 👨‍🌾 General Farming Assistant
- Answers questions related to sowing, soil preparation, irrigation, fertilisers, pest management, and storage.
- Uses Gemini with information from the agricultural knowledge base.
- Provides simple and practical farming guidance.


## 🏗️ System Architecture

The system follows a modular workflow architecture using n8n.

**Overall processing flow:**

1. **Ask:** Farmer sends a text message, photograph, voice note, or location through Telegram.
2. **Understand:** The system identifies the input type, topic, crop, and location.
3. **Find Answer:** The AI Agent selects the appropriate workflow or tool.
4. **Reply:** The response is simplified and translated into the farmer's preferred language.
5. **Remember:** Farmer details, conversation history, and question-answer records are stored for future interactions.

### Architecture Overview

```text
              FARMER
                 |
                 v
          TELEGRAM BOT
                 |
                 v
        MAIN N8N WORKFLOW
                 |
                 v
             AI AGENT
                 |
       +---------+----------+
       |         |          |
       v         v          v
   CROP       WEATHER     MARKET
   HEALTH     FORECAST    PRICES
       |         |          |
       v         v          v
  GEMINI +    OPEN-METEO  DATA.GOV.IN
  KNOWLEDGE              (AGMARKNET)
  BASE
       |
       +----------------------+
                              |
                              v
                    GENERAL FARMING
                         ASSISTANT
                              |
                              v
                       REPLY BUILDER
                              |
                              v
                       TELEGRAM REPLY
                              |
                              v
                    SUPABASE / DATA STORE

## ⚙️ The Eight n8n Workflows


The project is organised into eight modular workflows:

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

**Knowledge ingestion process:**

1. Identify active, not-yet-ingested document records from Google Sheets.
2. Retrieve agricultural PDFs from Google Drive or URLs.
3. Extract text from documents.
4. Split extracted content into smaller chunks.
5. Generate embeddings using Gemini.
6. Store the embeddings in the Supabase vector store.
7. Retrieve relevant information when answering farmer questions.

The ingestion process includes handling broken document links, clearing old chunks, and controlling processing batches to manage API limits.

## 🗄️ Farmer Data and Conversation Memory

The system is designed to maintain relevant farmer information for personalised follow-up conversations.

Information includes:

- Farmer name and Telegram ID.
- Village and location.
- Crop details.
- Preferred language.
- Alert preferences.
- Recent conversation history.
- Question, topic, and answer records.

Only necessary information should be stored, with appropriate protection for farmer data.

## 🌐 Language and Communication Features

The Telegram assistant is designed to support:

- Text-based questions.
- Crop photographs.
- Voice notes and voice transcription.
- Shared farmer locations.
- Telugu and Hindi, including mixed-language messages.
- Responses in the farmer's preferred language.

## 🛡️ Safety and Error Handling

The project follows important safety principles:

- **No invented data:** Market prices and weather forecasts must come from their respective data sources.
- **No unsupported chemical doses:** Chemical recommendations must be grounded in reliable sources.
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

During the project development, we focused on addressing:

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
