# AI Customer Inquiry Management

Built using n8n and Google Gemini.

This workflow receives customer inquiries, classifies them into Sales, Support, or General categories, generates AI responses, and saves the results in Google Sheets.

# Automated Customer Inquiry Workflow

## Project Overview
This project is an AI-powered customer inquiry automation workflow built using **n8n and Google Gemini AI**. It automatically analyzes customer inquiries, classifies them into relevant categories, and generates professional responses.

## Tools & Technologies
- n8n – Workflow Automation
- Google Gemini AI – Inquiry Classification and Response Generation
- Google Sheets – Customer Data Storage and Human Review Tracking

## Workflow Process
1. Customer submits an inquiry through an n8n form.
2. Gemini AI analyzes the customer's name and inquiry.
3. The inquiry is classified into one of four categories:
   - Pricing
   - Services
   - Support
   - General
4. AI generates a polite and professional response.
5. Customer details, inquiry, category, and AI response are saved in Google Sheets.
6. Each response is marked **Pending** for human review.
7. A human must review and approve the response before it is sent to the customer.

## Human Approval
The workflow includes a human review process to prevent unverified AI-generated responses from being sent directly to customers.

- Human Approval: Pending
- Final Approved Response: Blank until approval

## Testing
Tested the workflow with multiple fictional customer inquiries to verify classification and response generation.

## Learning Outcomes
- Building AI-powered workflows in n8n.
- Integrating Google Gemini AI.
- Automating customer inquiry classification.
- Generating professional AI responses.
- Connecting Google Sheets with n8n.
- Implementing a human-in-the-loop approval process.

## Project Status
Completed – AI response generation and data storage are working. Human approval remains pending for manual review.
