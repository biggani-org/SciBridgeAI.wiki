Welcome to the SciBridgeAI wiki!

# **Proposal: Development of an AI-Powered Research Assistant for Bangladeshi Undergraduate Students**  

## **1. Introduction**  
### **1.1 Background & Motivation**  
Bangladeshi undergraduate students, particularly those in private and public universities, often face significant challenges in understanding research methodologies, identifying research topics, and effectively communicating with potential supervisors for higher studies. While AI-based educational tools are emerging globally, there is no **dedicated AI agent fine-tuned to address the specific needs of Bangladeshi students** in research guidance, networking, and skill development.  

To bridge this gap, we propose developing an **AI-powered research assistant** based on a **customized open-source Large Language Model (LLM)**. This AI assistant will provide **real-time research guidance**, **personalized topic recommendations**, and **networking opportunities** with scientists and student communities. The AI will be bilingual (**Bangla & English**) and will operate as an **invitation-only, cloud-based system**, ensuring security and controlled user access.  

## **2. Research Problem & Objectives**  
### **2.1 Identified Research Gaps**  
- **Lack of AI-driven research guidance**: No existing AI models are tailored to **Bangladeshi students** for academic research.  
- **Limited knowledge of research methodologies**: Students struggle with understanding how to conduct research, what to study, and how to find research topics.  
- **Weak networking opportunities**: Students lack direct connections to **Bangladeshi scientists and mentors** globally.  
- **Ineffective communication with supervisors**: Many students do not know how to write formal emails or approach professors for guidance.  

### **2.2 Objectives of the Project**  
1. **Develop an AI-powered research assistant** that provides guidance on research methodologies and topic selection.  
2. **Personalize research topic recommendations** by analyzing student-provided LinkedIn profiles or CVs.  
3. **Enable networking support** by connecting students with Bangladeshi scientists, mentors, and research communities worldwide.  
4. **Train students in academic communication skills**, helping them craft effective emails and research proposals.  
5. **Ensure accessibility & security** through an **invitation-only, multi-factor authentication (MFA) system**.  

## **3. Methodology & Technical Implementation**  
### **3.1 AI Model Selection & Training**  
We will utilize an **open-source LLM** to ensure flexibility and affordability. The most suitable models include:  
- **Mistral-7B** – lightweight and efficient for real-time responses.  
- **LLaMA-2 (Meta AI)** – optimized for multilingual support (Bangla & English).  
- **Falcon-40B** – powerful text-based NLP model.  

The model will be **fine-tuned** using the following **data sources**:  
- **Research papers** from open-access sources.  
- **Articles & discussions** from **biggani.org** (partner organization).  
- **Curated student queries & feedback** from real user interactions.  

### **3.2 AI Fine-Tuning Techniques**  
- **LoRA (Low-Rank Adaptation):** Reduces the computing cost of fine-tuning large models.  
- **Retrieval-Augmented Generation (RAG):** Ensures AI provides verified responses by **searching** biggani.org & other academic databases.  
- **Supervised Learning:** Uses expert-verified training data to improve research topic recommendations.  

### **3.3 Deployment & Cloud Infrastructure**  
- The AI will be **cloud-based**, utilizing free hosting services for open-source projects.  
- Initial deployment on **Hugging Face Spaces** or **Google Colab** for model hosting.  
- Frontend built using **Next.js** (serverless architecture).  
- No permanent **CV storage**; data will be processed in real-time.  

### **3.4 User Access & Security**  
- **Invitation-only access** (controlled by an operations team).  
- **Multi-Factor Authentication (MFA)** for security.  
- Students verify accounts using **university email addresses**.  

## **4. Student Interaction & Features**  
### **4.1 Personalized Research Assistance**  
- Students upload their **CVs or LinkedIn profiles**, and the AI extracts **keywords** to recommend research topics.  
- AI suggests **Bangladeshi-relevant research areas** based on existing publications.  

### **4.2 Research Networking & Mentorship**  
- AI connects students to **Bangladeshi scientists** globally.  
- AI recommends **potential supervisors** based on student interests.  
- AI provides **mentorship opportunities** with senior students and researchers.  

### **4.3 Skill Development in Academic Communication**  
- AI provides **guidelines for writing emails** to professors.  
- AI offers **training materials & templates** for research proposals.  

## **5. Funding & Collaboration**  
### **5.1 Crowdfunding for Cloud Hosting & Expansion**  
- The project will be **open-source** on **GitHub**, allowing global contributors.  
- Crowdfunding platforms such as **GoFundMe or Kickstarter** will be used to raise funds for cloud hosting.  
- **Donation tiers** will be offered (e.g., contributors receive early access or special recognition).  

### **5.2 Academic & Industry Collaboration**  
- Open to **research groups, universities, and AI development companies**.  
- Potential partnerships with **university research departments** to integrate AI-assisted research training.  

## **6. Expected Outcomes & Impact**  
### **6.1 Deliverables**  
1. **A functional AI-powered research assistant** available as a web-based chatbot.  
2. **An open-source repository** for continued development and collaboration.  
3. **Increased student engagement** with research through AI-driven mentorship.  
4. **A connected global network** of Bangladeshi scientists and research mentors.  

### **6.2 Measuring Success**  
- **Number of students using the AI** for research topic selection.  
- **Number of successful student-supervisor connections** made via the AI.  
- **Community contributions & improvements** on GitHub.  

## **7. Challenges & Risk Management**  
### **7.1 Technical Challenges**  
- **Avoiding hallucinations & misinformation**: AI will use **verified sources & confidence scoring**.  
- **Scalability concerns**: The system will start small, using **free cloud resources**, and expand with crowdfunding.  

### **7.2 Security & Privacy**  
- **User data protection:** AI will follow **data privacy standards** to protect student information.  
- **Controlled access:** The invitation-only model ensures secure usage.  

## **8. Conclusion**  
This project aims to **democratize research guidance** for Bangladeshi undergraduate students by providing a **free, AI-powered research mentor**. By leveraging **open-source AI**, **biggani.org data**, and **academic partnerships**, we will create a **sustainable and scalable platform** that enables students to **find research topics, connect with mentors, and develop communication skills for higher studies**.  

With **crowdfunding support**, **academic collaborations**, and an **open-source development model**, this AI-powered research assistant has the potential to **transform Bangladesh’s research ecosystem** and **empower the next generation of scientists and scholars**.  




