# AI-Driven B2B Outreach Automation & Marketing Machine

This repository contains the architecture and workflow for a high-efficiency, automated business development pipeline designed for the **Logistics & Supply Chain sector in Northern Italy**.

## 🚀 Overview
By orchestrating **n8n**, **Google Gemini (LLM)**, and **Google Sheets**, this system automates the end-to-end B2B sales funnel. It reduces manual lead processing time by **95%** while maintaining high levels of personalization in outreach.

## 🛠️ Technical Stack
* **Workflow Orchestration:** n8n
* **Artificial Intelligence:** Google Gemini AI (Generative AI for hyper-personalization)
* **Database/CRM:** Google Sheets API
* **Email Delivery:** SMTP Integration (Aruba Dedicated Server)
* **Lead Identification:** Custom JSON data structures

## 🌟 Key Features
* **Hyper-Personalization:** Analyzes company-specific data to generate context-aware B2B proposals in Italian and English.
* **Robust Workflow Logic:** Includes complex loops, data validation, and automated CRM status updates.
* **Rate Limiting:** Integrated wait-timers to respect API limits and ensure 100% deliverability.
* **Professional Branding:** Automated HTML/CSS signature injection for consistent corporate identity.

## 📋 How it Works
1.  **Lead Retrieval:** Fetches prospect data from an optimized Google Sheet.
2.  **AI Analysis:** The Gemini node processes the company profile and generates a tailored business pitch.
3.  **Delivery:** The system sends a professional email via a dedicated SMTP server.
4.  **Feedback Loop:** Automatically updates the lead status to "Sent Successfully" and adds timestamps.
5.  **Cool-down:** Implements a strategic delay to manage server load and prevent spam flagging.

## 🛡️ Security Note
This repository contains the `.json` workflow architecture. **No private API keys or credentials are included.** Users must configure their own credentials in n8n to execute the flow.

---
**Developed by Amin Khakpour** *Strategic Engineer & AI Automation Enthusiast* [LinkedIn](https://www.linkedin.com/in/aminkhakpour/) | [Email](mailto:amin.khakpour@simulationteam.com)
