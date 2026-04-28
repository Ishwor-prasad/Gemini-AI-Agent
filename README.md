
# Gemini-AI-Agent
# n8n AI Chat Agent Workflow

A conversational AI agent built with n8n that responds to chat messages
using Google Gemini as the language model with persistent memory.

## Workflow Overview

**Project:** GeminiWorkflow

**Tag:** safalai  

## How It Works

1. **Trigger** - Listens for incoming chat messages
2. **AI Agent** - Processes the message using an AI Agent node
3. **Google Gemini** - Powers the responses as the Chat Model
4. **Memory** - Stores conversation history for context-aware replies

## Nodes Used

| Node | Purpose |
|------|---------|
| Chat Trigger | Receives user messages |
| AI Agent | Orchestrates the AI response |
| Google Gemini | Language model for generating replies |
| Memory | Maintains conversation context |

## Setup

1. Import the `.json` workflow file into your n8n instance
2. Add your **Google Gemini API key** in the credentials
3. Activate the workflow
4. Start chatting!

## Requirements

- n8n Cloud or self-hosted n8n
- Google Gemini API key
