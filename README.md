# Text-to-Speech Converter using Amazon Polly 🎙️💻
<img width="918" height="425" alt="image" src="https://github.com/user-attachments/assets/f5ed5549-c813-4ceb-b15c-cf1035c70f8a" />
<img width="910" height="506" alt="image" src="https://github.com/user-attachments/assets/4868754e-62c7-4df1-96f1-e9e744e0b809" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7580f96b-99b9-4048-ac9d-0b4798d11796" />



🚀 This is my **cloud-based project** where I built a **Text-to-Speech Converter** leveraging the power of AWS services — **Amazon Polly, AWS Lambda, API Gateway, S3, and IAM**.  
It was developed as part of my **AWS Semester Project**.

---

## 🔍 Project Overview
This application allows users to **enter text and hear it spoken aloud** using **Amazon Polly’s realistic neural voices**.  
The backend logic is handled by **AWS Lambda**, integrated via **API Gateway**, and hosted on **Amazon S3**, all in a **serverless architecture**.

---

## 🛠️ AWS Services Used
- **Amazon Polly** → Natural Text-to-Speech conversion  
- **AWS Lambda** → Backend function to process requests  
- **Amazon API Gateway** → API integration for client access  
- **Amazon S3** → Hosting & storage for audio files  
- **AWS IAM** → Secure access & role management  

---

## 📄 Documentation
A detailed **Project Report** with step-by-step setup, architecture diagram, Lambda code, and real-world applications is available here:  
👉 [Project Report PDF]: https://drive.google.com/file/d/16orWOOVrlxuR31a9kTXI-08U9joDncYg/view?usp=sharing

---

## 🎥 Demo Videos
- 📺 **Implementation Demo** → watch here: https://drive.google.com/file/d/1E1Xcg7_YXe1wD1_Lh0696UNoglMp1DzT/view?usp=sharing
---

## 🏗️ Architecture Flow
1. User submits text via API/console  
2. Request hits **API Gateway**  
3. **Lambda** function calls **Amazon Polly**  
4. Polly generates speech audio  
5. Audio file stored in **Amazon S3**  
6. User can download or play the file  



 
