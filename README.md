# TrendPulse

TrendPulse is a fashion and beauty trend intelligence tool that tracks the velocity of keywords across fashion and beauty categories using live news data. Unlike a general-purpose AI chatbot, TrendPulse's chat interface uses retrieval-augmented generation (RAG) — every answer is grounded in structured, continuously-updated trend data rather than the model's training knowledge, so users get specific, current numbers (e.g., week-over-week velocity, rising/falling status) instead of generic guesses.

Built with Python, Streamlit, and the Claude API.

## Tech Stack
- Python
- Streamlit
- Claude API (Anthropic)
- NewsAPI
- Supabase

## Core Features
- Automated daily data pipeline pulling and scoring trend velocity across 24 fashion/beauty keywords
- Structured Supabase backend storing trend history and linked source articles
- Natural-language chat interface where users can ask about specific trends, with answers retrieved from live tracked data and generated via the Claude API
- Interactive dashboard visualizing trend velocity and status over time