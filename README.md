# StudyBuddyAI

An intelligent quiz generation and assessment platform powered by large language models. StudyBuddyAI dynamically creates educational quizzes across any topic with customizable difficulty levels, providing an interactive learning experience with automated evaluation and detailed performance analytics.

## Overview

StudyBuddyAI transforms any subject matter into structured learning assessments through AI-driven question generation. The platform supports multiple question formats, adapts to user-defined difficulty levels, and delivers real-time feedback with comprehensive result tracking. Built with production-ready architecture, the system ensures reliable question generation through robust error handling and structured output validation.

## Key Features

- **Dynamic Question Generation**: Generates contextually relevant questions on any topic using advanced LLM capabilities
- **Multiple Question Types**: Supports multiple-choice questions and fill-in-the-blank formats
- **Adaptive Difficulty**: Three-tier difficulty system (Easy, Medium, Hard) for personalized learning
- **Interactive Assessment**: Real-time quiz interface with immediate answer validation
- **Performance Analytics**: Detailed scoring with per-question feedback and correct answer explanations
- **Data Export**: Export quiz results to CSV format for record-keeping and analysis
- **Robust Error Handling**: Retry mechanisms and structured validation ensure reliable question generation

## Technical Architecture

### Core Components

**Question Generation Engine**
- Implements LangChain's output parsers for structured LLM responses
- Pydantic models enforce strict schema validation for question integrity
- Retry logic with configurable attempts ensures generation reliability
- Separate prompt templates optimized for each question type

**Quiz Management System**
- Session-based state management for seamless user experience
- Dynamic question rendering based on selected format
- Case-insensitive answer evaluation with whitespace normalization
- Result aggregation and DataFrame generation for analytics

**LLM Integration**
- Groq API integration for high-performance inference
- Llama 3.1 8B Instant model for fast, accurate question generation
- Configurable temperature settings for response variability
- Environment-based API key management

### Design Patterns

- **Separation of Concerns**: Modular architecture with distinct layers for generation, validation, and presentation
- **Structured Output Parsing**: Pydantic models ensure type safety and data integrity
- **Template-Based Prompting**: Reusable prompt templates with variable injection
- **Exception Handling**: Custom exception classes with detailed error logging

## Technology Stack

**Frontend & Interface**
- Streamlit: Interactive web application framework
- Session state management for multi-step quiz workflows

**AI & Machine Learning**
- LangChain: LLM orchestration and prompt management
- LangChain Groq: High-performance LLM provider integration
- Groq API: Ultra-fast inference with Llama 3.1 8B Instant

**Data Processing & Validation**
- Pydantic: Data validation and schema enforcement
- Pandas: Data manipulation and CSV export functionality

**Configuration & Environment**
- Python-dotenv: Environment variable management
- Modular settings configuration

**Deployment**
- Docker containerization support
- Kubernetes manifests for scalable deployment

## Project Structure

```
StudyBuddyAI/
├── src/
│   ├── generator/          # Question generation logic
│   ├── models/             # Pydantic data schemas
│   ├── prompts/            # LLM prompt templates
│   ├── llm/                # LLM client configuration
│   ├── config/             # Application settings
│   ├── utils/              # Helper functions and quiz management
│   └── common/             # Logging and exception handling
├── application.py          # Streamlit application entry point
├── requirements.txt        # Python dependencies
└── Dockerfile              # Container configuration
```

## Getting Started

### Prerequisites

- Python 3.13+
- Groq API key

### Installation

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Set environment variable: `GROQ_API_KEY=your_api_key`
4. Run the application: `streamlit run application.py`

## Usage

1. Select question type (Multiple Choice or Fill in the Blank)
2. Enter a topic of study
3. Choose difficulty level
4. Specify number of questions (1-10)
5. Generate and attempt the quiz
6. Review results with detailed feedback
7. Export results to CSV for analysis

## Technical Highlights

- **Structured Output Generation**: Leverages Pydantic output parsers to ensure LLM responses conform to strict schemas, eliminating parsing errors and ensuring data quality
- **Retry Mechanisms**: Implements exponential backoff and configurable retry logic to handle transient LLM API failures
- **Type Safety**: Comprehensive use of Pydantic validators for runtime type checking and data sanitization
- **Modular Design**: Clean separation between generation logic, data models, and presentation layer enables maintainability and extensibility
- **Production Readiness**: Includes logging, error handling, and deployment configurations for scalable production use

