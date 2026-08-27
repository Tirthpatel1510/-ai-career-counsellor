# AI Career Counsellor — Persona-Based Web Application

## 1. Project Title
AI Career Counsellor — A Persona-Based Career Guidance Web App using the Gemini API

## 2. Problem Statement
Students often get generic, one-size-fits-all career advice. Different questions (technical skills vs. placements vs. higher studies vs. entrepreneurship) need different expert perspectives. This app lets a student ask one question and receive tailored guidance from one or more specialized AI career counsellor personas, and compare their advice side by side.

## 3. Objective
Build a single-file, frontend-only web application that uses the Gemini API and persona-based prompt engineering to generate meaningfully different career guidance responses depending on the selected persona(s).

## 4. Design Concept
The app is built around a single visual idea — **"Four Advisors, One Question."** A compass diagram on the landing screen shows the four personas as four directions around the student's question at the centre. Each advisor has its own accent colour (teal / amber / violet / coral) that carries through their selection card and their response, styled as an **advisory memo** on cream paper against a navy backdrop — so at a glance the student can tell which advisor said what, and the four perspectives are easy to compare.

## 5. Personas
| # | Persona | Focus Area |
|---|---------|------------|
| 1 | Technical Career Counsellor | AI/ML, programming, technical skills, projects |
| 2 | HR & Placement Counsellor | Resume, interviews, employability, placement prep |
| 3 | Academic & Research Counsellor | Higher studies, MS/M.Tech, PhD, research, certifications |
| 4 | Entrepreneurship Counsellor | Startups, business ideas, freelancing, product development |

## 6. Prompt Cards

### Persona 1: Technical Career Counsellor
| Element | Value |
|---|---|
| Role | Senior Technical Career Counsellor specializing in AI, ML and Software Engineering |
| Audience | Undergraduate ICT / Computer Science students |
| Context | Student is asking about technical skills, programming, AI/ML, or projects |
| Format | Recommendation → Skills to Develop → Project Suggestions → Career Roadmap |
| Constraints | Practical, realistic advice. No job/salary guarantees. Under 160 words |
| Language | Selected by user (English / Hindi / Gujarati / Hinglish) |

### Persona 2: HR & Placement Counsellor
| Element | Value |
|---|---|
| Role | Experienced HR & Placement Counsellor with campus recruitment background |
| Audience | Final-year students preparing for placements |
| Context | Student is asking about resumes, interviews, or employability |
| Format | Recommendation → Key Actions → Employability Tips |
| Constraints | Encouraging but honest. No placement guarantees. Under 160 words |
| Language | Selected by user |

### Persona 3: Academic & Research Counsellor
| Element | Value |
|---|---|
| Role | Academic & Research Career Counsellor |
| Audience | Students considering higher studies or research |
| Context | Student is asking about MS/M.Tech, PhD, or certifications |
| Format | Recommendation → Suitable Study Paths → Preparation Steps |
| Constraints | Balanced view of benefits/challenges. No admission guarantees. Under 160 words |
| Language | Selected by user |

### Persona 4: Entrepreneurship Counsellor
| Element | Value |
|---|---|
| Role | Entrepreneurship & Startup Career Counsellor |
| Audience | Students exploring startups or freelancing |
| Context | Student is asking about business ideas, startups, or product-building |
| Format | Recommendation → Validation Steps → Skills Needed → Risks |
| Constraints | Realistic about risk/effort. No success guarantees. Under 160 words |
| Language | Selected by user |

## 7. Technology Used
- HTML5, CSS3, Vanilla JavaScript (single file — `index.html`)
- Google Gemini API (`gemini-3.6-flash` via `generateContent`)
- No frameworks, no backend — runs entirely in the browser

## 8. Gemini API Integration
- The app sends **one single API request** containing all selected personas' Prompt Cards plus the user's question.
- Gemini is instructed to return a structured **JSON** response with one entry per persona, which is then parsed and rendered separately in the UI — avoiding multiple redundant API calls.
- If the question is unrelated to careers/education, every persona is instructed to reply "I don't know."

## 9. Application Screenshots
_Add 2–3 screenshots here after running the app (see `/assets` folder)._

## 10. How to Run the Application
1. Download or clone this repository.
2. Open `index.html` directly in any modern browser (Chrome/Edge/Firefox).
3. Get a free Gemini API key from **Google AI Studio** (https://aistudio.google.com/app/apikey).
4. Paste the API key into the "Gemini API Key" field once — the app saves it in your browser's local storage so you don't need to paste it again on future visits. It is never written to a file or committed to this repository. Use the "clear saved key" link to remove it.
5. Enter a career question, select one or more advisors, choose a language, and click **Consult the Advisors**.

## 11. Sample Questions
1. "Should I prepare for placements or pursue higher studies?"
2. "I know Python but do not have any projects. What should I do?"
3. "Should I become an AI Engineer, Data Scientist, or Software Developer?"

## 12. Sample Outputs
_Add sample response screenshots/text here after testing._

## 13. Team Members
- Kawal Preet Kaur

## Security Note
No API key is committed to this repository. The key is entered by the user at runtime and used only within the browser session.
