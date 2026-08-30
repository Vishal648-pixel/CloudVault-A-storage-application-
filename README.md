# ☁️ CloudVault

### Secure Cloud Storage Platform Using AWS

CloudVault is a **full-stack cloud storage platform** that enables users to securely authenticate, upload, store, and manage files through a modern web interface.

The application integrates multiple **AWS services** for authentication, scalable cloud storage, database management, notifications, content delivery, and domain management.

---

## ✨ Features

- 🔐 Secure user authentication using Amazon Cognito
- 📁 Upload and store files using Amazon S3
- 🗂️ File management through a web interface
- 📊 Storage usage and quota management
- 🔔 Storage usage notifications using Amazon SNS
- ⚡ Fast content delivery using Amazon CloudFront
- 🌐 Custom domain management using Amazon Route 53
- 🗄️ File and application metadata management using Amazon DynamoDB
- 🚫 Upload restriction when the configured storage limit is reached
- 📱 Responsive and modern user interface

---
## 🛠️ Technology Stack

### Frontend

- React
- TypeScript
- HTML5
- CSS3
- Tailwind CSS
- Vite

### Backend

- Node.js
- Express.js
- JavaScript
- REST APIs

### AWS Services

| AWS Service | Purpose |
|---|---|
| **Amazon Cognito** | User authentication and identity management |
| **Amazon S3** | Secure cloud-based file storage |
| **Amazon DynamoDB** | Application and file metadata management |
| **Amazon SNS** | Storage usage notifications |
| **Amazon CloudFront** | Fast content delivery |
| **Amazon Route 53** | DNS and custom domain management |

---

## 🔄 Application Workflow

1. Users authenticate through **Amazon Cognito**.
2. Authenticated users can upload files through the CloudVault interface.
3. The frontend communicates with the backend using **REST APIs**.
4. The backend processes file-related requests.
5. Files are stored securely in **Amazon S3**.
6. File metadata is managed using **Amazon DynamoDB**.
7. **Amazon CloudFront** enables efficient content delivery.
8. Storage usage is tracked against the configured quota.
9. **Amazon SNS** sends notifications when the configured storage threshold is reached.
10. New uploads are restricted when the storage limit is exceeded.

---
Images -
<img width="1892" height="858" alt="Screenshot 2026-07-16 013234" src="https://github.com/user-attachments/assets/701f107d-6bae-4513-beb2-d62b4eda6615" />

<img width="1875" height="802" alt="Screenshot 2026-07-16 004934" src="https://github.com/user-attachments/assets/1358d586-9c39-4ea4-b119-ee64e2dfeca3" />

<img width="1883" height="795" alt="Screenshot 2026-07-16 004952" src="https://github.com/user-attachments/assets/b2a8266f-11fe-44b2-86dd-14f8e51a76df" />

<img width="1582" height="797" alt="Screenshot 2026-07-16 005055" src="https://github.com/user-attachments/assets/ffec7dfe-c4ec-479b-bd50-8256d9fc7600" />

<img width="1907" height="917" alt="Screenshot 2026-07-10 003846" src="https://github.com/user-attachments/assets/9c39b70c-dc21-4023-a0e2-b82036ba41b0" />

<img width="1318" height="800" alt="Screenshot 2026-07-14 000548" src="https://github.com/user-attachments/assets/75285097-7b3b-46ac-9c8a-f9d71ebcfb7b" />
