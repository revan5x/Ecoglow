# 🌱 Ecoglow – Transforming Organic Waste into Value

### AI-Powered Sustainability Platform for Smart Waste Reuse

> Helping households reduce organic waste through AI-powered composting guidance and natural skincare recommendations.

---

## 🌍 Overview

**Ecoglow** is an AI-powered web application that enables users to repurpose everyday organic waste into valuable resources through personalized composting guidance and DIY natural skincare recommendations. By combining computer vision, generative AI, and an intuitive user experience, the platform promotes sustainable living and informed waste management.

- 🌐 **Live Demo:** https://www.eco-glow.in
- 🚀 **Status:** MVP • Actively Developed
- 📅 **Last Updated:** July 2026

---

## 🎯 Business Problem

Organic waste represents one of the largest contributors to landfill emissions, yet most households lack practical guidance on sustainable reuse.

Key challenges include:

- Approximately **931 million tonnes** of food waste are generated globally each year.
- Organic waste in landfills produces methane, a greenhouse gas significantly more harmful than CO₂.
- Consumers often lack awareness of practical waste reuse methods.
- Existing solutions focus on either composting or skincare, rather than providing an integrated, AI-assisted experience.

---

## 🎯 Project Objective

Develop an AI-powered sustainability platform that enables users to:

- ♻️ Identify organic waste through text or image input.
- 🌱 Generate personalized composting recommendations.
- 🧴 Discover safe DIY natural skincare applications.
- 📊 Encourage sustainable household practices through accessible, data-driven recommendations.

## 💡 Solution Overview

Ecoglow combines computer vision and generative AI to help users transform everyday organic waste into valuable resources. Users can identify waste items through text or image input and receive personalized recommendations for sustainable reuse.

For every detected item, the platform generates:

- 🌱 **Composting Guidance** – preparation methods, decomposition time, nutrient composition, and best practices.
- 🧴 **DIY Skincare Recommendations** – natural formulations, usage instructions, skin suitability, and safety precautions.

Built with a lightweight, mobile-first architecture, Ecoglow delivers fast recommendations while maintaining an accessible and responsive user experience.

---

## ✨ Key Features

- 🤖 **AI-Powered Waste Identification**
  - Text and image-based waste recognition
  - Google Cloud Vision for image detection
  - Groq LLaMA 3 for personalized recommendations

- ♻️ **Personalized Sustainability Recommendations**
  - Composting guidance
  - DIY natural skincare formulations
  - Safety tips and best practices

- 🔐 **User Authentication**
  - Secure Firebase Authentication
  - Personalized user experience
  - Foundation for future premium features

- 📱 **Responsive Web Experience**
  - Mobile-first interface
  - Lightweight frontend
  - Accessible and intuitive design

---

## 📊 Business Impact & Product KPIs

### Business Value

- Promotes sustainable household waste management
- Encourages environmentally responsible consumer behavior
- Simplifies access to practical waste reuse methods
- Demonstrates the application of AI for sustainability and circular economy initiatives

### Product KPIs

| Metric | Target |
|---------|---------|
| Recommendation Response Time | < 3 seconds |
| Image Recognition Accuracy | >85% |
| Authentication Success Rate | >95% |
| Mobile Compatibility | Fully Responsive |
| AI Recommendation Availability | Real-time |

---

## 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| **Frontend** | HTML5, Tailwind CSS, Vanilla JavaScript, GSAP |
| **Backend** | Node.js, Express.js |
| **AI Services** | Google Cloud Vision API, Groq LLaMA 3 |
| **Authentication** | Firebase Authentication |
| **Deployment** | Vercel / Railway |

---

## ⚙️ System Workflow

```text
User Input (Text/Image)
        │
        ▼
Google Vision API (Image Detection)
        │
        ▼
Groq LLaMA 3 Recommendation Engine
        │
        ▼
Composting + Skincare Recommendations
        │
        ▼
Web Dashboard & User Interface
```

---

## 📂 Project Structure

```text
ecoglow/
├── server.js          # Backend API
├── index.html         # Landing page
├── scan.html          # Waste scanner
├── login.html         # Authentication
├── main.js
├── scan.js
├── styles.css
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 14+
- GROQ API Key
- Google Cloud Vision credentials

### Installation

```bash
git clone https://github.com/revan5x/ecoglow.git
cd ecoglow
npm install
```

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key
GOOGLE_APPLICATION_CREDENTIALS=./final.json
PORT=3000
```

Run the application:

```bash
node server.js
```

Open the frontend using Live Server or any static server.

---

## 💻 Usage

- Enter an organic waste item or upload an image.
- Receive AI-generated composting guidance.
- View DIY skincare recommendations.
- Sign in with Firebase Authentication for personalized access.

---

## 📈 Project Outcomes

### Current Status

- ✅ AI-powered waste scanner
- ✅ Composting recommendation engine
- ✅ DIY skincare recommendation engine
- ✅ Firebase Authentication
- ✅ Responsive web interface

The project currently serves as a functional MVP demonstrating how AI can support sustainable waste management through practical consumer recommendations.

## 🚀 Future Enhancements

- Premium sustainability recommendations and personalized user experiences
- User analytics dashboard with waste reduction insights
- Community-driven challenges and recipe sharing
- AI-powered sustainability insights and impact tracking
- B2B integrations for environmental and waste management organizations
- Mobile application for on-the-go waste analysis
- Multi-language support for broader accessibility
---

## 📄 License

This project is licensed under the ISC License.

- GitHub: https://github.com/revan5x
- Website: https://www.eco-glow.in
- Report issues: https://github.com/revan5x/ecoglow/issues
