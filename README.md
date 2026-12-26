IMSciences AI Helpdesk — Peshawar

Live URL: https://imsciences-ai-helpdesk.ai.studio/

A student project, not an official IMSciences service. Please confirm fees, deadlines and policies with the university.

Problem

Students and applicants need answers about admissions, entry tests, fees, scholarships, attendance, exams, hostel and documents. These are spread across notices, portals and offices, and a general AI chatbot can easily invent a deadline, fee amount or policy.

How the Agent Works

The helpdesk separates answer writing (Gemini) from routing and retrieval (plain TypeScript code):

User Question: The student asks in the AI chat.
Intent Detection: Keyword rules in server.ts classify the question.
Knowledge Retrieval: Knowledge base entries are scored and ranked, and matching programs, scholarships and offices are added.
Grounded Answer: Gemini receives this context with instructions not to invent details. Sources are returned with the answer.
Office Handoff: Recognised personal cases, such as "check my application status", show the relevant office's contact details.
Fallback: If the Gemini key is missing or the call fails, rule-based answers are returned.
Tools & Data Used
Frontend: React 19, TypeScript, Vite, Tailwind CSS, Lucide icons
Backend: Express (server.ts)
AI SDK: @google/genai, server side only, reading GEMINI_API_KEY
Dataset (src/data/imsciencesData.ts): 9 knowledge entries, 17 programs, 7 scholarships, 20 offices, 5 notices and 5 deadlines
API routes: /api/health, /api/chat, /api/knowledge, /api/offices, /api/programs, /api/scholarships
Test Results

API tests run on 26 December 2026 against a local production build without a Gemini key, so they test the fallback engine.

ID	Test	Actual Result	Status
T1	Test slip question	Returned test slip policy	PASS
T2	Attendance rule	Returned 75% attendance rule	PASS
T3	Fee challan payment	Returned fee guidance	PASS
T4	Available scholarships	Returned scholarship list	PASS
T5	How to apply	Returned application steps	PASS
T6	Hostel question	Returned hostel information	PASS
T7	"Check my application status"	Handed off to Admissions Office	PASS
T8	ERP password reset	Handed off to System & ERP Office, but the reply text was about attendance	FAIL
T9	Unrelated question (weather on Mars)	Returned test slip policy instead of saying it could not verify	FAIL
T10	Empty request	HTTP 400, "Message is required"	PASS
T11	Live Gemini answers	Not run	Not run
T12	Mobile layout	Not run	Not run
