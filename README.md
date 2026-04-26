# eAI-Ticket-Resolutor

**AI-powered trouble ticket resolution system for e& (Etisalat)** with multilingual support (English + Hindi), RAG-based retrieval, 5-level fallback chain, CSAT tracking, and weekly automated reporting.

## Features

✅ **Multilingual NLP** - Hindi (Devanagari + Hinglish) + English  
✅ **RAG with 5-Level Fallback** - Historical tickets → KB → Broad search → LLM → Human  
✅ **IoT-Aware** - Special handling for device offline, sensor errors, data sync  
✅ **CSAT Tracking** - AI vs Human resolution quality with gap analysis  
✅ **Weekly Reports** - HTML reports with improvement recommendations  
✅ **Self-Learning** - Human feedback captured, weekly retraining  
✅ **Explainability** - Every resolution cites its sources  

## Architecture

![Architecture](./docs/architecture.png)

## Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/eai-ticket-resolutor.git
cd eai-ticket-resolutor

# Start all services
docker-compose up -d

# Generate sample data
python scripts/generate_sample_data.py

# Seed vector database
python scripts/seed_vector_db.py

# Run API
python src/main.py

# Generate weekly report
python scripts/generate_report.py --week-end 2025-11-23
