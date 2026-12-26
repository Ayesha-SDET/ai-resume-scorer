# AI Resume Scorer & Evaluator Pipeline

A small Python pipeline that reads resumes from a folder, scores each one against a job description using an LLM, validates the structured JSON response, and logs the results to a CSV with charts and a ranked leaderboard. It also includes an interactive web interface built with Gradio.

**Live demo:** [add your demo link here]

Built in Google Colab as a hands-on project covering file handling, API calls, prompting for structured output, JSON parsing and validation, and data storage.

> **Disclaimer:** This is a learning project. AI scoring can be inconsistent and biased, so it should not be used to make real hiring decisions.

## Features

- **Multi-format extraction:** reads text from `.pdf` and `.txt` resumes in a folder.
- **Structured output:** the prompt requires JSON-only responses matching a fixed schema.
- **Pydantic validation:** enforces field types, score ranges (0-100) and list limits (max 3 strengths and gaps), so malformed responses are caught rather than saved.
- **Retry handling:** retries on API errors and on responses that fail validation.
- **Incremental logging:** appends results to `scores.csv` and skips resumes that have already been scored.
- **Analytics:** charts comparing overall fit, skills match, experience match and clarity, plus a ranked candidate table.
- **Web interface:** upload a resume, edit the job description, and get validated feedback in the browser (Gradio).

## How it works

```
resumes/  ->  extract text  ->  prompt + Gemini  ->  JSON  ->  pydantic validation  ->  scores.csv  ->  charts + ranking
```

## Tech stack

- Python 3 (Google Colab)
- [Google Gen AI SDK](https://github.com/googleapis/python-genai) with a Gemini model (`gemini-3.5-flash-lite`)
- [Pydantic v2](https://docs.pydantic.dev/) for schema validation
- `pypdf` for PDF text extraction
- Pandas, Matplotlib and Seaborn for storage and visualisation
- [Gradio](https://www.gradio.app/) for the web interface

## Quick start

### 1. Install dependencies

```sh
pip install google-genai pypdf pydantic pandas matplotlib seaborn gradio
```

### 2. Add your API key

Get a key from [Google AI Studio](https://aistudio.google.com/).

- **In Colab (recommended):** open the key icon in the left sidebar, add a secret named `GOOGLE_API_KEY`, and enable notebook access.
- **Locally:** set it as an environment variable:

```sh
export GOOGLE_API_KEY="your-api-key"
```

Never paste your key into the notebook or commit it to the repository.

### 3. Add resumes

Create a `resumes/` folder next to the notebook and add `.pdf` or `.txt` files. Use fictional or anonymised resumes only.

```
.
├── resumes/                # your .pdf / .txt resumes
├── scores.csv              # generated results
├── resume_scorer.ipynb     # the notebook
└── README.md
```

### 4. Set the job description and run

Edit the job description in the notebook, then run all cells. The notebook processes each resume, saves results to `scores.csv`, and displays the charts and leaderboard.

## Web app (Gradio)

The project includes an interactive web interface built with Gradio. Upload a resume, edit the job description, and get validated feedback from Gemini on screen.

**Live demo:** [add your demo link here]

### Run it yourself

1. Install Gradio (already included in the install command above): `pip install gradio`
2. Add your `GOOGLE_API_KEY` as a Colab secret (or environment variable).
3. Run the Gradio cell in the notebook. It prints a local URL, plus a temporary public link if `share=True` is set.

### How to use it

1. Upload a `.pdf` or `.txt` resume.
2. Paste or edit the job description.
3. Click **Submit** to see the scores, strengths, gaps and summary.

Responses go through the same Pydantic validation as the batch pipeline, so malformed model output is caught before it reaches the screen.

> **Privacy:** Please don't upload real personal data. Uploaded text is sent to Google's Gemini API for processing. Use sample or fictional resumes.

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

## Example output after a run

Sample resumes were used for this run, scored against an IT Support Analyst job description.

```
--- Candidate Strengths and Gaps Profile ---

📁 Resume1.pdf | Overall Score: 82 | Clarity: 90
- Summary: A strong fit for the IT Support Analyst role, with recent and direct
  experience in end-user support, hardware/software troubleshooting and ticketing
  systems. Office 365 is not mentioned, but the helpdesk and user migration
  background aligns well with the job requirements.
- 💪 Strengths: Direct hands-on end-user support and troubleshooting experience;
  Strong background in IT service management and ticketing; Excellent customer
  communication and user migration experience
- ⚠️ Gaps: No explicit Office 365 administration; Active Directory experience
  limited to basic user account setup

📁 Resume2.pdf | Overall Score: 62 | Clarity: 60
- Summary: Direct, recent experience as an IT Support Analyst covering
  troubleshooting and ticketing, but the resume has conflicting summary
  information about an unrelated medical career and leans heavily toward
  software QA.
- 💪 Strengths: Recent IT Support Analyst experience with hardware and software
  issues; Familiarity with ticketing and incident management; Troubleshooting in
  Windows-based environments
- ⚠️ Gaps: Summary references an unrelated career; Limited mention of Active
  Directory basics; Background leans toward QA and testing rather than IT support

📁 Resume5.pdf | Overall Score: 35 | Clarity: 85
- Summary: An experienced customer service manager with a strong contact centre
  and team leadership background, but the resume lacks the technical IT support
  skills the role requires.
- 💪 Strengths: Strong customer communication and support background; Experience
  with ticketing-adjacent tools like Zendesk; Clear, well-structured resume
- ⚠️ Gaps: No evidence of IT hardware or software troubleshooting; Lacks Windows
  and Office 365 administration experience; No Active Directory experience
```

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
