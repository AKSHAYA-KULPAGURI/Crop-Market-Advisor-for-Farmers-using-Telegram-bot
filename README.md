# CROP MITRA

## Project Overview
Crop Mitra is an AI-powered farming assistance project designed to help farmers access agricultural information through Telegram.

The system aims to provide information about crop diseases, weather conditions, mandi market prices, and general farming practices.

## Objectives
- Assist farmers with preliminary crop disease identification.
- Provide weather forecasts and farming advisories.
- Retrieve agricultural commodity prices from mandi markets.
- Provide general farming guidance.
- Make agricultural information accessible through Telegram.

## Technologies Used
- n8n – Workflow automation
- Telegram Bot API – Farmer communication
- Google Gemini – AI-powered image analysis
- Open-Meteo API – Weather forecasts
- Agmarknet / data.gov.in – Market price information
- Supabase – Database and storage (planned/integration stage)

## Main Modules

### 1. Weather Forecasting
Retrieves seven-day weather forecasts and generates farming advisories based on rainfall, temperature, and wind speed.

### 2. Market Price Advisor
Retrieves commodity prices and filters records based on crop, state, district, and market.

### 3. Crop Disease Diagnosis
Designed to analyse crop images and provide preliminary disease suggestions.

### 4. General Farming Assistant
Designed to answer questions about farming practices, irrigation, soil preparation, and crop care.

### 5. Telegram Integration
Provides a chat interface and routes farmer requests to the appropriate workflows.

## Project Architecture
The project uses modular n8n workflows to connect Telegram, external APIs, AI services, and database components.

## Project Status
Weather forecasting and market price workflows have been developed and tested. Other modules and complete Telegram integration are under development.

## Future Enhancements
- Voice interaction
- Agricultural knowledge base integration
- Talk to an expert

## Disclaimer
AI-assisted crop assessments are preliminary, not confirmed diagnoses. Forecasts and market prices depend on external data sources and may change. Verify important farming decisions with agricultural experts and official sources.
