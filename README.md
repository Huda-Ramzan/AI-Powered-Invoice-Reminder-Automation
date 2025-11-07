# 💬 Automated Invoice Reminder Agent (n8n + Discord + Email + Invoice Ninja)

## 📖 Overview
This project is an **AI-powered invoice reminder system** built using **n8n**.  
The workflow automatically checks for overdue invoices in **Invoice Ninja**, interacts with users through **Discord**, and sends **personalized email reminders** to customers.

It’s designed to save time on manual follow-ups, combining intelligent message handling with automated email communication.

---

## ⚙️ Tech Stack
- **n8n (Automation Platform)** — handles all logic and workflow orchestration  
- **Google Gemini Chat Model** — AI agent that processes data and generates messages  
- **Invoice Ninja API** — fetches all pending or overdue invoices  
- **Discord Bot** — sends messages to a server channel or waits for responses  
- **Email Node (Gmail or SMTP)** — sends out reminder emails to customers  
- **Docker** — runs n8n locally or in a containerized environment  

---

## 🧠 Workflow Explanation

### 1️⃣ Schedule Trigger
The workflow starts automatically on a defined schedule (e.g., daily).  
You can configure how frequently the agent runs to check for overdue invoices.

### 2️⃣ Agent Node
The **Agent** connects with the **Google Gemini Chat Model** and **Simple Memory** to analyze invoice data.  
It decides which customers have overdue invoices and generates a suitable email reminder message.

### 3️⃣ Get Many Invoices (Invoice Ninja)
This node connects to your **Invoice Ninja** account and retrieves all invoices.  
It filters those that are overdue or unpaid.

### 4️⃣ Structured Output Parser
This ensures that the AI agent’s response (such as list of customers, invoice details, etc.) fits the required structured JSON format.

### 5️⃣ Split Out
Breaks the list of overdue invoices into separate items for looping.

### 6️⃣ Loop Over Items
Iterates through each invoice/customer individually.

### 7️⃣ Discord Interaction
- Sends a message to your Discord server (for review or approval).
- Waits for a response to decide the next step.
- If approved (boolean = true), it proceeds to send an email.

### 8️⃣ IF Node
Checks if the Discord response was `true` (approval).  
If yes → proceeds to send an email.  
If no → stops for that particular customer.

### 9️⃣ Send Email
Sends a professional reminder email to the customer using data from the workflow.
How to Import This Workflow


Example email fields (JavaScript expressions used):
```javascript
To: {{$json["customer_email"]}}
Subject: `Invoice Reminder: Invoice #{{$json["invoice_number"]}} is Overdue`
Text: `Hello {{$json["customer_name"]}}, this is a reminder that invoice #{{$json["invoice_number"]}} of amount {{$json["amount_due"]}} is overdue. Please make payment at your earliest convenience.`
How to Import This Workflow

