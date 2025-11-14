# WhatsApp OAuth Setup Guide

## Prerequisites
- Meta Developer Account
- Business Verification (for production)
- n8n instance running

---

## Step 1: Create Meta Developer App

### Instructions:
1. Visit **[Meta Developers Portal](https://developers.facebook.com/)**
2. Click **"Create App"**
3. Select **"Business"** as app type
4. Fill in required details:
   - **App Name**
   - **Contact Email** 
   - **Business Use Case** (Optional)
5. Click **"Create App"**

> 📌 *Your app dashboard will be ready for configuration.*

---

## Step 2: Add WhatsApp Product

1. From left sidebar → Click **"+ Add Products"**
2. Find and select **"WhatsApp"**
3. Click **"Set Up"**

> ⚠️ A test phone number will be automatically generated for development.

---

## Step 3: Generate Access Tokens

### Token Types:

#### A. Temporary Token (Testing)
- **Location:** WhatsApp → API Setup → Temporary Access Token
- **Validity:** 24 hours
- **Use Case:** Development and testing

#### B. Permanent Token (Production)
**Steps:**
1. Navigate to **Business Settings** → **System Users**
2. Create a new System User
3. Assign **Admin** permissions
4. Generate token with permissions:
   - 'whatsapp_business_messaging'
   - 'whatsapp_business_management'


Note: This token doesn't expire and should be stored securely.



## WhatsApp Business API Integration Guide

### Step 4: Retrieve Essential IDs
**Location:** WhatsApp → API Setup

| Field | Example | Description |
|-------|---------|-------------|
| Phone Number ID | `123456789123456` | Your business phone identifier |
| WhatsApp Business Account ID | `987654321987654` | Your WABA ID |
| Business Phone Number | `+1 555 555 5555` | Customer-facing number |

🎯 **Required for n8n configuration**

---

### Step 5: Configure Webhooks

### Step 5.1 — Access Webhook Settings
**Navigate to:** WhatsApp → Configuration → Webhooks  
Click **"Edit Callback URL"**

### Step 5.2 — Configure Webhook URL

**Production URL:**
```text
https://YOUR-N8N-DOMAIN/webhook/whatsapp
```

### Step 5.3 — Set Verify Token
       ```
     Verify Token: plemdo_ai_secure_webhook

         ```
## Step 5.4 — Subscribe to Events

Enable the following webhook events in your WhatsApp Business API configuration:

### Required Webhook Events
- ✅ **messages** - Incoming and outgoing messages
- ✅ **message_template_status_update** - Template approval status updates
- ✅ **message_status** - Message delivery and read status
- ✅ **phone_number_name_updates** - Business name verification status


## Step 6: Configure n8n Credentials

### Navigation Path:

n8n → Settings → Credentials → WhatsApp Cloud API

### Credential Configuration:

| Field | Value | Description |
|-------|-------|-------------|
| **Access Token** | `Your permanent token` | Your WhatsApp Business API permanent access token |
| **Sender Phone Number ID** | `From API setup` | Phone number ID obtained from API setup |
| **Base URL** | `https://graph.facebook.com/v19.0` | Facebook Graph API endpoint |

### 💾 Save your credentials securely 



## 🔧 Configuration Guide

### Credentials Summary

| Component | Source |
|-----------|--------|
| Access Token | WhatsApp Business API |
| Phone Number ID | API Setup Page |
| WABA ID | API Setup Page |
| Business Phone Number | API Setup Page |
| Webhook Verify Token | Custom secure string |

### Troubleshooting

| Issue | Solution |
|-------|----------|
| Token Issues | Regenerate system user token |
| Webhook Failures | Verify URL and token consistency |

| Message Delivery | Check phone number status and permissions |
