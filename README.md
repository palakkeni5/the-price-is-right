# The Price is Right - Autonomous AI Deal Finder

  

An advanced multi-agent AI system that autonomously monitors RSS feeds for deals, estimates their true value using ensemble machine learning models, and sends push notifications when great bargains are discovered.

  

This is a Capstone project of Udemy course [LLM Engineering: Master AI, Large Language Models & Agents
](https://www.udemy.com/course/llm-engineering-master-ai-and-large-language-models/) by [Ligency Team](https://www.udemy.com/user/ligency-team/) and [Ed Donner](https://www.udemy.com/user/ed-donner-3/)
  

## 🎯 Project Overview

  

This project represents the culmination of an 8-week journey to master Large Language Model (LLM) engineering. The system combines multiple AI agents, fine-tuned models, and retrieval-augmented generation (RAG) to create an intelligent deal-finding assistant that runs continuously in the background.

  

### Key Features

  

-  **🤖 Multi-Agent Architecture**: 7 specialized agents working in together

-  **📊 Ensemble Pricing**: Combines 3 different ML models for accurate price estimation

-  **🔍 Smart Deal Scanning**: Uses GPT-4 with structured outputs to parse RSS feeds

-  **📱 Real-time Notifications**: Push notifications via Pushover when deals are found

-  **💾 Persistent Memory**: Tracks previously seen deals to avoid duplicates

-  **🌐 Interactive UI**: Real-time Gradio interface with 3D visualizations

-  **☁️ Cloud Deployment**: Uses Modal for serverless model hosting

  

## 🏗️ System Architecture

  



## 🚀 Getting Started

  

### Prerequisites

  

- Python 3.8+

- Anaconda/Miniconda

- OpenAI API key

- Hugging Face token

- Modal account (for model deployment)

- Pushover account (for notifications)

  

### Installation

  
  

### Additional Configuration

  

1.  **RSS Feeds**: Edit `agents/deals.py` to add/modify RSS feed sources

2.  **Deal Threshold**: Adjust the discount threshold in the planning agent

3.  **Update Frequency**: Modify the timer interval in the Gradio UI (default: 60 seconds)

  

## 🎮 How to Run the Project

 

The web interface will:

- Open automatically in your browser

- Display a real-time log of agent activities

- Show discovered deals in a table format

- Update every 60 seconds with new opportunities

- Include a 3D visualization of the vector database

  

## 📊 Project Demo

  

### Example Workflow

  

1.  **Deal Discovery**: Scanner agent fetches from RSS feeds (DealNews, Slickdeals, etc.)

2.  **Deal Processing**: GPT-4 Mini extracts structured deal information

3.  **Price Estimation**: Three models provide price estimates:

-  **Specialist Agent**: Fine-tuned LLaMA 3 model (deployed on Modal)

-  **Frontier Agent**: GPT-4 with RAG lookup against 400K product database

-  **Random Forest Agent**: Traditional ML with transformer embeddings

4.  **Ensemble Decision**: Linear regression combines all estimates

5.  **Deal Evaluation**: If discount > $50, trigger notification

6.  **User Notification**: Push notification sent via Pushover

  

### Sample Output

  
  

## 🛠️ Technical Details

  

### Model Architecture

  

-  **Fine-tuned LLaMA 3 8B**: Specialized for price estimation using LoRA

-  **Vector Database**: 400K products stored in ChromaDB with sentence transformers

-  **Ensemble Method**: Linear regression weights for optimal combination

-  **Structured Outputs**: Pydantic BaseModel for reliable JSON parsing

  

### Key Components

  

-  **Agent Framework**: Base class with logging and color-coded output

-  **Memory System**: JSON persistence for tracking discovered deals

-  **Modal Integration**: Serverless GPU deployment with caching

-  **RSS Processing**: BeautifulSoup and feedparser for web scraping

-  **UI Components**: Gradio Blocks for advanced interface building

  

## 📁 Project Structure

  

## 🎯 Use Cases & Extensions

  

### Potential Applications

  

1.  **Financial Trading**: Analyze company reports for stock price predictions

2.  **Real Estate**: Monitor property listings for undervalued opportunities

3.  **Inventory Management**: Track competitor pricing for dynamic adjustments

4.  **Research Alerts**: Monitor academic papers or patent filings

  

### Suggested Improvements

- [ ] Database integration (replace JSON memory)

- [ ] More RSS feed sources

- [ ] Advanced filtering and categorization

- [ ] Email notifications alongside push notifications

- [ ] Historical deal tracking and analytics

- [ ] Machine learning model retraining pipeline

  

## 🏆 Credits

  

This project was created as the capstone of an 8-week Large Language Model Engineering course. It demonstrates advanced concepts including:

  

- Multi-agent AI systems

- Fine-tuning transformer models

- Retrieval-Augmented Generation (RAG)

- Ensemble machine learning

- Production ML deployment

- Autonomous AI workflows

  

### Technologies Used

  

-  **Languages**: Python

-  **ML Frameworks**: Transformers, PyTorch, Scikit-learn

-  **LLM APIs**: OpenAI GPT-4, Hugging Face

-  **Vector Databases**: ChromaDB

-  **Cloud Platform**: Modal

-  **Web Framework**: Gradio

-  **Notifications**: Pushover

-  **Data Processing**: Pandas, BeautifulSoup, feedparser

  

### Course Journey

  

-  **Week 1-2**: Frontier models

-  **Week 3-4**: Open source models and code generation

-  **Week 5**: RAG implementation with vector databases

-  **Week 6**: Fine-tuning frontier models

-  **Week 7**: Creating specialized models that outperform GPT-4

-  **Week 8**: Multi-agent systems and production deployment

  

## 📝 License

  

This project is for educational purposes. Please ensure compliance with API terms of service and website scraping policies.

  

## 🤝 Credits

 - [LLM Engineering Github Repo ](https://www.udemy.com/user/ligency-team/)   

 - Instructor - [Ed Donner](https://github.com/ed-donner)


---

  

*Built with ❤️ as a demonstration of advanced LLM engineering techniques*
