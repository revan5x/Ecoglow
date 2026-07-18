# Ecoglow - Setup & Deployment Guide

## Overview

Ecoglow is a full-stack web application that integrates GROQ AI and Google Cloud services. This document provides comprehensive instructions for local development setup and deployment.

## System Requirements

| Component | Specification |
|-----------|---------------|
| **Runtime** | Node.js 14.x or higher with npm 6.x+ |
| **IDE** | VS Code, Sublime Text, or equivalent |
| **Optional Tools** | Live Server extension (for local HTML development server) |
| **Credentials** | GROQ API key, Google Cloud service account (JSON) |

## Installation & Configuration

### 1. Repository Setup

```bash
# Fork the upstream repository via GitHub UI
# Clone your fork to your local machine
git clone https://github.com/<your-username>/ecoglow.git
cd ecoglow
```

### 2. Dependency Installation

```bash
npm install
```

Installs all required Node.js packages as defined in `package.json`.

### 3. Environment Configuration

Create a `.env` file in the project root with the following variables:

```env
GROQ_API_KEY=<your-groq-api-key>
GOOGLE_APPLICATION_CREDENTIALS=./final.json
PORT=3000
```

**Configuration Details:**

- **GROQ_API_KEY**: Obtain from [GROQ Console - API Keys](https://console.groq.com/keys)
  - Navigate to the console and generate a new API key
  - Paste the key value here (keep confidential)
  
- **GOOGLE_APPLICATION_CREDENTIALS**: Path to your Google Cloud service account JSON
  - Download your service account credentials from Google Cloud Console
  - Place the `final.json` file in the project root directory
  - Ensure this file is added to `.gitignore` to prevent credential exposure

- **PORT**: Server listening port (default: `3000`)
  - Modify if port 3000 is unavailable on your system

### 4. Backend Server Initialization

```bash
node server.js
```

The backend API server will start on the configured port and establish connections to external services.

### 5. Frontend Application

Open the HTML entry point using Live Server or your preferred local development server:

- **VS Code**: Right-click the HTML file → "Open with Live Server"
- **Alternative**: Serve via `npx http-server` or similar

## Pre-Deployment Checklist

- [ ] `.env` file created with all required variables
- [ ] `final.json` (Google credentials) present in project root
- [ ] `.gitignore` configured to exclude `.env` and `final.json`
- [ ] `npm install` completed without errors
- [ ] Backend server starts successfully on the specified PORT
- [ ] Frontend loads in browser without console errors
- [ ] Environment variables validate correctly

## Troubleshooting

| Issue | Resolution |
|-------|-----------|
| Port already in use | Modify PORT in `.env` or terminate the process using the port |
| Missing credentials file | Verify `final.json` exists in project root |
| Module not found error | Run `npm install` again and verify `package.json` integrity |
| API connection errors | Confirm GROQ_API_KEY is valid and not expired |

## Security Notes

⚠️ **Critical**: Never commit `.env` or `final.json` to version control. Ensure `.gitignore` includes these files.

---

**Last Updated**: 2026-07-18 | **Version**: 1.1
