# 🏥 OPD Help-Desk Chatbot
### 🤖 Built Using Prompt Engineering – No-Code AI Project

**Course:** Prompt Engineering, AI & Machine Learning  
**Program:** MBA Healthcare Management  
**Institution:** Chitkara Business School, Chitkara University  
**Day:** Day 1 – First Hospital Chatbot  
**Author:** Athrv Arora

---

## 🌟 Project Overview

The **OPD Help-Desk Chatbot** is an AI-powered virtual assistant developed for a fictional hospital named **Sunrise Multispeciality Hospital**.

The chatbot is designed to help patients and visitors get quick answers to common OPD-related queries without waiting for hospital staff.

It communicates in **English, Hindi, and Punjabi**, making healthcare information more accessible to different groups of patients.

### 🎯 Key Features

- 🕒 **OPD Timings:** Provides information about outpatient department timings.
- 💰 **Consultation Fees:** Answers questions related to doctor consultation charges.
- 🛡️ **Insurance Information:** Provides basic information about accepted insurance facilities.
- 🌐 **Multilingual Support:** Responds in English, Hindi, and Punjabi.
- 🚫 **Medical Safety:** Refuses to provide diagnosis, prescriptions, or medical advice.
- 🚨 **Emergency Guidance:** Directs patients to call **108** in case of an emergency.
- 💬 **Patient Assistance:** Provides simple, clear, and patient-friendly responses.

---

## ⚙️ How I Built It

I developed this chatbot using Prompt Engineering techniques rather than writing traditional application code.

**Step 1: System Prompt Creation**  
Created a system prompt containing hospital information, chatbot responsibilities, response formats, and safety instructions.

**Step 2: Gemini API Integration**  
Used the Gemini API through Google Colab to generate AI-powered chatbot responses.

**Step 3: Gradio Chat Interface**  
Used Gradio to create an interactive chat window where users could ask questions and receive responses.

**Step 4: Prompt Testing and Improvement**  
Tested different prompts and compared weak prompts with improved prompts through A/B testing.

**Step 5: NotebookLM Analysis**  
Uploaded the session data to NotebookLM to analyse the prompts and identify which instructions produced better responses.

---

## 🧠 My Final System Prompt

The following system prompt defines how the chatbot behaves:

> You are an OPD Help-Desk Assistant for Sunrise Multispeciality Hospital.
>
> Your responsibility is to assist patients with general hospital-related queries.
>
> **Instructions:**
> 1. Answer questions about OPD timings, consultation fees, and insurance information using the provided hospital knowledge.
> 2. Communicate in English, Hindi, or Punjabi according to the user's preferred language.
> 3. Keep responses short, clear, polite, and easy to understand.
> 4. Never provide medical diagnosis, treatment recommendations, prescriptions, or medication advice.
> 5. If a user asks for medical advice, politely explain that you cannot provide medical guidance and recommend consulting a qualified doctor.
> 6. If a user describes an emergency, immediately advise them to call 108 or visit the nearest emergency department.
> 7. Never invent hospital timings, fees, doctors, or insurance policies. If information is unavailable, ask the user to contact the hospital help desk.
> 8. Maintain a professional, empathetic, and patient-friendly tone.
>
> Your main goal is to provide accurate hospital information while maintaining patient safety.

---

## 📸 Project Screenshots

### 💬 Multilingual Chatbot Response

**Hindi Language Response**

![Hindi Chatbot Response](screenshots/day1-chatbot-hindi-answer.png)

*Screenshot showing the chatbot responding to a user's query in Hindi.*

---

## 📚 What I Learned

- Learned how to create effective system prompts using Prompt Engineering.
- Understood how prompt quality influences AI responses through A/B testing.
- Learned how Gemini API, Google Colab, and Gradio can be used to build an interactive AI chatbot.
- Understood the importance of AI safety, multilingual communication, and responsible AI in healthcare.

---

## 📂 Project Files

| File Name | Description |
|---|---|
| 📓 `Day1_Your_First_Hospital_Chatbot.ipynb` | Google Colab notebook containing the chatbot implementation. |
| 📊 `prompt_log_day1.csv` | Records of prompts tested during the experiment. |
| 🧠 `notebooklm_source_pack_day1.md` | Source material uploaded to NotebookLM for prompt analysis. |
| 📄 `Day1_Lab_Report.docx` | Complete laboratory report documenting the project. |

---

## 🛠️ Technologies & Tools Used

- 🤖 **Google Gemini API** – AI-powered response generation.
- ☁️ **Google Colab** – Cloud-based notebook environment.
- 💬 **Gradio** – Interactive chatbot interface.
- 🧠 **Prompt Engineering** – Designing and improving AI instructions.
- 📚 **NotebookLM** – Analysing prompt experiments and learning outcomes.
- 📊 **A/B Testing** – Comparing weak and strong prompts.

---

## 🎓 Skills Demonstrated

- Prompt Engineering
- Generative AI Fundamentals
- LLM Interaction
- Gemini API Integration
- No-Code AI Application Development
- A/B Prompt Testing
- Healthcare Chatbot Design
- AI Safety and Responsible AI
- Multilingual AI Communication

---

## 🚀 Future Scope

The chatbot can be further improved by adding:

- 📅 Online OPD appointment booking.
- 👨‍⚕️ Doctor availability and department information.
- 🏥 Real-time hospital information integration.
- 💳 Online consultation fee and payment information.
- 📱 WhatsApp chatbot integration.
- ⭐ Patient feedback and satisfaction collection.

---

## ⚠️ Disclaimer

This project is developed for educational purposes as part of the MBA Healthcare Management course.

Sunrise Multispeciality Hospital is a fictional hospital used for demonstration. The chatbot is not a substitute for professional medical advice, diagnosis, or treatment.

For medical emergencies in India, call **108** or seek immediate emergency medical assistance.

---

### 🙌 Acknowledgement

Developed as part of **Day 1: Prompt Engineering, AI & Machine Learning** at Chitkara Business School.

**Learning how to use AI to make healthcare services smarter, faster, and more patient-friendly!** 🏥🤖

#PromptEngineering #ArtificialIntelligence #HealthcareAI #GeminiAI #MBAHealthcareManagement #ChitkaraUniversity #GoogleColab #Gradio #GenerativeAI #HealthcareInnovation
