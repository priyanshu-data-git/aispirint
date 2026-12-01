API key is AQ.Ab8RN6L5pGLPntGPHNovMmJaE9EfnUoDJ2yfSr-Fx3SVA0UV7A

# SkillSync AI — Resume–Job Match Intelligence

A zero-dependency, single-file (`index.html`) Resume–Job Match Checker built for hackathons. It combines a **deterministic offline skill & context engine** with **Gemini AI deep analysis**, post-LLM skill validation, and tailored resume bullet suggestions.

---

## Features

* **Dual Analysis Modes**
  * **Smart Analysis (Offline):** Runs locally in the browser with zero network dependency using canonical skill dictionaries, regex boundary normalization, clause-level negation detection, and weighted scoring.
  * **Gemini AI Analysis:** Sends the resume and job description to the Gemini REST API (`generateContent`) with automatic model fallback, request timeouts (`AbortController`), structured JSON output (`responseMimeType: "application/json"`), and deterministic score recalculation.
* **Edge-Case & Trap Protection**
  * **Negative & Learning Context Detection:** Flags phrases like *"no experience with..."*, *"never used..."*, *"not familiar with..."*, or *"currently learning..."* instead of blindly counting them as confirmed skills.
  * **False-Equivalence Guardrails:** Keeps distinct technologies separate (such as `Java` vs. `JavaScript`, `Git` vs. `GitHub`, `React` vs. `React Native`, and `MySQL` vs. `PostgreSQL`) while normalizing true aliases (`JS` → `JavaScript`, `React 18` → `React`, `HTML5` → `HTML`).
  * **Deduplication & Priority Weighting:** Deduplicates repeated mentions and assigns higher weight to required skills than preferred/bonus skills.
* **Executive Dashboard & Demo Tools**
  * Animated radial fit gauge, KPI summary cards, confirmed/missing/flagged skill chips, a prioritized **"Learn First"** roadmap, one-click **Copy Summary**, and built-in test scenario presets (*Negative Resume*, *False-Match Trap*, *Duplicate Trap*).
  * AI-generated resume bullet suggestions with one-click copy buttons when using Gemini AI.

---

## Project Structure

```text
.
├── index.html          # Complete standalone application (HTML, CSS, and JavaScript)
├── gemini_prompts.md   # Prompt templates and validation notes used for Gemini integration
└── README.md           # Project overview, setup, prompt documentation, and demo guide

Analyze the candidate's resume against the job description.
Rules:
1. Do NOT count a skill as matched if the resume says the candidate has no experience, never used it, is not familiar, or only wants to learn it.
2. Distinguish distinct technologies (e.g., Java vs JavaScript, Git vs GitHub, React vs React Native).
3. Only include skills that are actually relevant to the job description and supported by the resume for "confirmedSkills".

Return ONLY valid JSON with this exact schema:
{
  "confirmedSkills": ["string"],
  "missingPriorities": [
    { "skill": "string", "reason": "short actionable reason" }
  ],
  "suggestedBullets": ["string"]
}

RESUME:
${resumeText}

JOB DESCRIPTION:
${jobText}
