# FoodRoute - Backend API

## Application Database

**Application DB Connection String:** `postgresql://db_appdb_6a15a5d30e6c93817e9da03c_user:%25lWLlH4e3jpDDA%24Fel0201iPXZGWldpr@ep-square-mud-akhip1m8.c-3.us-west-2.aws.neon.tech:5432/AppDB_6a15a5d30e6c93817e9da03c?sslmode=require`

## Web API

**WebApi URL:** https://webapi6a15a5d30e6c93817e9da03c-production.up.railway.app

**Swagger API Tester URL:** https://webapi6a15a5d30e6c93817e9da03c-production.up.railway.app/swagger

## Google APIs (Gemini, Maps, Speech-to-Text)

The backend can use a Google API key provided via the **GOOGLE_API_KEY** environment variable (set on Railway). Use it for Gemini LLM, Maps, and Speech-to-Text. Check **GET /api/google/status** and **GET /api/google/health** to verify the key is set and reachable.

## Recommended Tools

**Recommended SQL Editor tool (Free):** [pgAdmin](https://www.pgadmin.org/download/)

## Deployment

This backend is configured for Railway deployment using nixpacks.toml.
