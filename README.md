# AI Resume Scorer & Evaluator Pipeline

A small Python pipeline that reads resumes from a folder, scores each one against a job description using an LLM, validates the structured JSON response, and logs the results to a CSV with charts and a ranked leaderboard.

Built in Google Colab as a hands-on project covering file handling, API calls, prompting for structured output, JSON parsing and validation, and data storage.

> **Disclaimer:** This is a learning project. AI scoring can be inconsistent and biased, so it should not be used to make real hiring decisions.

## Features

- **Multi-format extraction:** reads text from `.pdf` and `.txt` resumes in a folder.  
- **Structured output:** the prompt requires JSON-only responses matching a fixed schema.  
- **Pydantic validation:** enforces field types, score ranges (0-100) and list limits (max 3 strengths and gaps), so malformed responses are caught rather than saved.  
- **Retry handling:** retries on API errors and on responses that fail validation.  
- **Incremental logging:** appends results to `scores.csv` and skips resumes that have already been scored.  
- **Analytics:** charts comparing overall fit, skills match, experience match and clarity, plus a ranked candidate table.

## How it works

```
resumes/  ->  extract text  ->  prompt + Gemini  ->  JSON  ->  pydantic validation  ->  scores.csv  ->  charts + ranking
```

## Tech stack

- Python 3 (Google Colab)  
- [Google Gen AI SDK](https://github.com/googleapis/python-genai) (`gemini-3.5-flash-lite`) a Gemini model  
- [Pydantic v2](https://docs.pydantic.dev/) for schema validation  
- `pypdf` for PDF text extraction  
- Pandas, Matplotlib and Seaborn for storage and visualisation

## Quick start

### 1\. Install dependencies

```sh
pip install google-genai pypdf pydantic pandas matplotlib seaborn
```

### 2\. Add your API key

Get a key from [Google AI Studio](https://aistudio.google.com/).

- **In Colab (recommended):** open the key icon in the left sidebar, add a secret named `GOOGLE_API_KEY`, and enable notebook access.  
- **Locally:** set it as an environment variable:

```sh
export GOOGLE_API_KEY="your-api-key"
```

Never paste your key into the notebook or commit it to the repository.

### 3\. Add resumes

Create a `resumes/` folder next to the notebook and add `.pdf` or `.txt` files. Use fictional or anonymised resumes only.

```
.
├── resumes/                # your .pdf / .txt resumes
├── scores.csv              # generated results
├── resume_scorer.ipynb     # the notebook
└── README.md
```

### 4\. Set the job description and run

Edit the job description in the notebook, then run all cells. The notebook processes each resume, saves results to `scores.csv`, and displays the charts and leaderboard.

## Output schema

Each resume produces a validated record like this:

```json
{
  "overall_score": 75,
  "skills_match": 70,
  "experience_match": 80,
  "clarity": 90,
  "strengths": [
    "Hands-on end-user support and troubleshooting experience",
    "Familiar with incident tracking and ticketing"
  ],
  "gaps": [
    "No explicit mention of Office 365 administration",
    "Limited Active Directory experience shown"
  ],
  "summary": "Strong recent hands-on support experience with a few gaps in administration tools."
}
```

## Example summary and final output after run

--- Candidate Strengths and Gaps Profile ---

**📁 Resume1.pdf | Overall Score: 82 | Clarity: 90
- Summary: Resume1 is a strong fit for the IT Support Analyst role, possessing recent and direct experience in end-user support, hardware/software troubleshooting, and ticketing systems. While specific mentions of Office 365 are absent, her overall helpdesk and user migration background align very well with the job requirements. 
- 💪 Strengths: Direct hands-on experience in end-user support and hardware/software troubleshooting; Strong background in IT service management processes and ticketing systems; Excellent customer communication and user migration experience
- ⚠️ Gaps: Explicit mention of Office 365 administration is missing; Active Directory experience is limited to basic user account setup.
  
**📁 Resume2.pdf | Overall Score: 62 | Clarity: 60
- Summary: The candidate has direct, recent experience as an IT Support Analyst covering hardware/software troubleshooting and ticketing, but the resume contains conflicting summary information regarding a medical career and leans heavily toward software QA.
- 💪 Strengths: Recent IT Support Analyst experience handling hardware and software issues; Familiarity with ticketing systems and incident management processes; Background in troubleshooting Windows-based environments
- ⚠️ Gaps: Summary section references an unrelated career as a Consultant Cardiologist; Limited mention of Active Directory basics in the skills section; Primary background heavily leans toward QA and testing rather than IT support
  
**📁 Resume5.pdf | Overall Score: 35 | Clarity: 85
-Summary: Paula Kendrick is an experienced customer service manager with a strong background in contact centre operations and team leadership, but her resume lacks the technical IT support skills required for the role.
- 💪 Strengths: Strong customer communication and support background; Experience with ticketing-adjacent tools like Zendesk; Clear and well-structured resume
- ⚠️ Gaps: No evidence of IT hardware or software troubleshooting; Lacks technical experience with Windows and Office 365 administration; No Active Directory experience

   
--------------------------------------------------------------------------------


## What I learned

- Reliable structured output starts with a precise prompt: a defined schema, a clear rubric, and a "JSON only" instruction.  
- Models don't always follow the format, so parsing, validation and retries are essential. Pydantic turns "looks like JSON" into a guarantee about types and ranges.  
- Scoring is subjective, so results are best treated as a rough signal rather than a verdict.  
- Keep secrets out of public notebooks.

## Limitations and next steps

- Scores depend heavily on the prompt and rubric and may favour certain wording or formats.  
- Compare results across different models and prompt versions.  
- Export the results to a shareable dashboard.

## Privacy

No real resumes or personal data are included in this repository. Please use anonymised or fictional samples when testing or sharing results.

## License

MIT

