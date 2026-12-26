IMSciences AI Helpdesk — Peshawar

Live URL: https://imsciences-ai-helpdesk.ai.studio/

A student project, not an official IMSciences service. Please confirm fees, deadlines and policies with the university.

Problem

IMSciences students and applicants need answers about admissions, entry tests, fees, scholarships, attendance, exams and documents. This information is spread across notices, portals and offices, and a general AI chatbot can easily invent deadlines, fee amounts or policies.

How the Agent Works

The helpdesk separates answer writing (Gemini) from routing and retrieval (plain TypeScript code):

Intent Detection: Keyword rules classify each question, such as fees, admissions or attendance.
Knowledge Retrieval: The server ranks knowledge base entries and picks matching programs, scholarships and offices.
Grounded Answer: Gemini is instructed to answer from verified IMSciences information only, and the response lists its sources.
Office Handoff: Personal cases, such as application status or portal login problems, are directed to the relevant office.
Fallback: If Gemini is unavailable, rule-based answers are returned instead.
Features
AI chat with source citations
Admissions, academics, scholarships, finance and documents modules
Campus services, notices and deadlines, office directory and tickets
Admin panel for adding knowledge entries (these reset when the server restarts)
Tech Stack

React 19, TypeScript, Vite, Tailwind CSS, Express and the Google Gemini API
