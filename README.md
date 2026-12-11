# Zero-shot Prompts for Hospital Operations
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School
| Day 1
**Author:** Sanskruti Pradhan 

## The idea
A zero-shot prompt gives the AI no examples, so the instructions must be
very clear. I used the R-T-C-F-C pattern: Role, Task, Context, Format, Constraints.  

## The five tasks
| Task | Weak score | Strong score |
|---|---|---| 
| Explain bed occupancy rate to front-desk staff | [3]/5 | [5]/5 | 
| Summarise a NABH news paragraph | [ 2]/5 | [4 ]/5 |
| Classify a patient complaint | [ 2]/5 | [ 5]/5 |
| Translate a fasting instruction to Hindi or Punjabi | [ 2]/5 | [5 ]/5 | 
| Email a TPA about a delayed claim | [ 2]/5 | [4 ]/5 |  
## Best prompt (example) 
"Role: Act as a professional hospital insurance and claims coordinator.
Task: Draft a polite, clear follow-up email to a Third-Party Administrator (TPA) requesting an update on a delayed cashless claim.
Context: The email is from the hospital's insurance/TPA desk. Use placeholders for patient name or UHID, insurer/TPA name, claim or pre-authorisation reference, admission date, submission date and pending documents because no case details have been supplied.
Format: Include a relevant subject line, professional greeting, concise explanation of the pending claim, request for current status and any outstanding requirements, courteous closing, and sender designation. Keep it under 180 words.
Constraints: Do not invent patient details, claim numbers, dates, amounts, diagnoses, policy terms or approval status. Do not include unnecessary sensitive patient information. Keep the tone professional and non-accusatory."

## What I learned
I learned how to write a polite and professional follow-up email to a TPA when a cashless claim is delayed. I also understood how to ask for updates and pending documents clearly while keeping patient details confidential and avoiding assumptions.
## Files 
-`prompts.md` - all five strong prompts, ready to reuse 
- `Zero_Shot_Prompt_Log.xlsx` - weak vs strong prompt log
- ## Skills shown
-  Zero-shot prompting | R-T-C-F-C prompt design | Prompt logging | CLO02
