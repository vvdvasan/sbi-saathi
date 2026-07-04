# SBI Saathi — Persistent Financial Co-Pilot

**SBI Hackathon 2026 · Theme: Agentic AI & Emerging Tech · Problem Statement: Digital Engagement**

**Team:** Danavasan V - Kumaraguru College of Technology – Automobile 
          Jasirdeen G - Kumaraguru College of Technology – Artificial intelligence and Data Science

---

## Overview

SBI Saathi is an agentic AI companion embedded in YONO that maintains **persistent memory** of a customer's financial goals, concerns, and life events across sessions. Unlike a stateless chatbot that resets every conversation, Saathi proactively initiates check-ins, tracks progress on remembered goals, and autonomously takes multi-step actions — functioning like a relationship manager who never forgets and is always available.

## Problem

- 70%+ of YONO users open the app only for routine transactions (balance checks, transfers)
- Engagement today is transactional and reactive, not relationship-driven
- Existing chatbots have no memory or continuity across sessions — no real relationship with the user

## Solution

A memory-augmented agent layer on top of YONO's existing transaction/profile data. It builds and updates a **customer memory graph** (goals mentioned, concerns raised, milestones hit) and runs an autonomous engagement loop:

**Ingest → Detect → Recall → Decide → Act → Update Memory → Surface**

This loop repeats autonomously, letting Saathi decide — without being prompted — whether to nudge the user, adjust a plan, prepare an application, or simply stay silent.

## Business Value

- **Higher engagement**: more frequent, deeper sessions
- **Organic cross-sell**: contextually-timed suggestions (SBI Life, Mutual Funds, loans) instead of generic banners
- **Reduced attrition**: relationship continuity makes the app sticky against fintech competitors
- **Higher AUM**: better goal completion rates
- **Higher NPS**: personalization at scale
- **Reusable architecture**: extensible to wealth management and SME banking

## Technology Stack

| Layer | Tech |
|---|---|
| Agent Orchestration | Claude / GPT-class LLM with function calling |
| Memory Layer | Vector DB (Pinecone/Weaviate) + PostgreSQL |
| Agent Framework | LangGraph (stateful, multi-turn decision loops) |
| ML Signal Detection | Lightweight classifiers for life-event detection from transaction patterns |
| Backend | FastAPI microservice (simulated YONO transaction API for demo) |
| Frontend | Chat interface + "memory timeline" dashboard |

## Demo Plan

Simulated sessions across Day 1 / Day 30 / Day 90 to demonstrate persistence and proactive autonomous action within a 3-minute live demo window.

## Status

🚧 Idea Submission phase — architecture and prototype in progress.
