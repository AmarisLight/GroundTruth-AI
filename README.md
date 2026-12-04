# GroundTruth AI

### AI-Powered Commercial Property Compliance & Viability Scorer

GroundTruth AI is an AI-powered PropTech decision-support tool that transforms unstructured property descriptions into structured compliance assessments, planning classifications, financial viability scores and actionable due diligence recommendations.

Independently designed, built and deployed by Olamide Oladeru.

[Live Application](https://groundtruth-ai.streamlit.app/) | [LinkedIn](https://www.linkedin.com/in/oladeru-olamide/)

## The Problem

Property investors, developers and real estate professionals must navigate complex planning regulations, building requirements, financial considerations and operational risks before making property acquisition decisions.

Property listings often contain incomplete or unstructured information, making preliminary assessments time-consuming and difficult to standardise.

GroundTruth AI was built to simplify this initial assessment process, surface potential risks and identify information requiring further investigation before committing significant resources.

## The Solution

GroundTruth AI uses generative AI to transform natural language property descriptions into structured, actionable assessments.

The application helps users:

- Identify potential planning and compliance risks.
- Understand likely property use classifications.
- Assess preliminary financial and commercial viability.
- Identify missing information and uncertainties.
- Prioritise pre-purchase due diligence activities.
- Generate downloadable property assessment reports.

## Target Users

- Commercial property investors.
- Property developers.
- Real estate agents and consultants.
- Property acquisition teams.
- Asset managers.
- Property professionals conducting preliminary due diligence.

## Key Features

| Feature | Description |
|---|---|
| Property Analysis | Converts unstructured property descriptions into structured assessments. |
| Financial Viability Scoring | Generates an indicative commercial viability score out of 100. |
| Planning Classification | Identifies likely planning and zoning classifications, highlighting uncertainty. |
| Compliance Risk Assessment | Identifies three priority compliance risks and verification requirements. |
| Missing Information Detection | Highlights unavailable information rather than assuming facts. |
| Multi-Market Support | Provides market-specific AI prompts for the UK and Canada. |
| Investment Assessment | Generates a preliminary assessment of potential opportunities and uncertainties. |
| Interactive Checklist | Provides five actionable pre-purchase due diligence tasks. |
| PDF Export | Generates downloadable property assessment reports. |

## How It Works

1. Select the relevant property market.
2. Enter a property description using natural language.
3. GroundTruth AI constructs a market-specific analysis prompt.
4. GPT-4o processes the property information against the assessment instructions.
5. The application parses the generated response into a structured property summary.
6. Users receive a detailed assessment, risk analysis and actionable checklist.
7. Users can export the assessment as a PDF report.

## Technical Architecture

```mermaid
flowchart TD
    A[User Property Description] --> B[Streamlit Interface]
    B --> C[Input Validation]
    C --> D[Market-Specific Prompt Engine]
    D --> E[OpenAI GPT-4o API]
    E --> F[Response Processing]
    F --> G[Property Summary]
    F --> H[Compliance and Viability Analysis]
    F --> I[Interactive Action Checklist]
    F --> J[PDF Report Generation]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and response processing. |
| Streamlit | Interactive user interface and deployment. |
| GPT-4o | Generative AI analysis. |
| OpenAI API | Large language model integration. |
| Python-dotenv | Environment variable management. |
| FPDF2 | PDF report generation. |
| GitHub | Version control and source code management. |
| Streamlit Community Cloud | Application hosting. |

## AI Implementation

The application uses a dedicated prompt generation module to construct structured, market-specific instructions for GPT-4o.

The prompt design incorporates:

- Market-specific regulatory context.
- Structured response formatting.
- Factual information extraction.
- Missing information identification.
- Explicit uncertainty handling.
- Currency preservation.
- Separation of supplied facts from assumptions.
- Practical due diligence recommendations.

These instructions are designed to reduce unsupported assumptions and improve response consistency.

The application does not treat AI-generated classifications as confirmed regulatory determinations.

## Product Development & Validation

GroundTruth AI was independently developed from problem identification through product design, technical implementation, deployment and evaluation.

Initial product validation included:

- 30 property assessments.
- Output validation against 10 known cases.
- Feedback collected from 20 test users.

The validation process focused on the usefulness of generated assessments, identification of relevant risks and the clarity of recommended actions.

## Example Use Case

### Vacant Development Land — Reading, Berkshire

A user submits a description of an approximately 1.8-acre vacant parcel of land located within a predominantly residential area.

The application generates:

- An indicative viability score of 50/100.
- Potential residential development considerations.
- Planning classification uncertainties.
- Environmental and infrastructure risks.
- Missing financial information.
- Five recommended due diligence actions.

The assessment demonstrates how GroundTruth AI can transform an unstructured property description into a practical preliminary investigation.

The score is AI-generated and is not an independently verified valuation or financial assessment.

## Product Design Principles

### Reduce Friction

Enable users to begin an assessment using a property description rather than completing lengthy forms.

### Make Complex Information Actionable

Present detailed AI analysis through structured summaries, prioritised risks and practical verification tasks.

### Handle Uncertainty Responsibly

Highlight missing information and distinguish potential classifications from confirmed facts.

### Support Human Decision-Making

Position AI as a preliminary research and decision-support tool rather than a replacement for professional expertise.

## Repository Structure

```text
GroundTruth-AI/
├── app.py
├── prompts.py
├── requirements.txt
├── .gitignore
└── README.md
```

- `app.py` — Application interface, OpenAI integration, response processing, interactive checklist and PDF export.
- `prompts.py` — Market-specific prompt generation and AI assessment instructions.
- `requirements.txt` — Application dependencies.
- `.gitignore` — Git exclusion configuration.

## Running the Application Locally

Clone the repository:

```bash
git clone https://github.com/AmarisLight/GroundTruth-AI.git
cd GroundTruth-AI
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root and provide your own OpenAI API key:

```text
OPENAI_API_KEY=your_api_key_here
```

Never commit your API key or `.env` file to a public repository.

Run the application:

```bash
streamlit run app.py
```

## Current Limitations

- Analysis depends on the quality and completeness of user-provided property information.
- Regulatory classifications are indicative and require independent verification.
- Financial viability scores are generated by the AI model rather than a validated financial scoring algorithm.
- The current implementation does not retrieve live planning records or authoritative regulatory documents.
- AI-generated outputs may contain inaccuracies.
- Regulatory requirements vary across jurisdictions.

## Future Roadmap

Potential future development opportunities include:

- Retrieval-Augmented Generation (RAG) using authoritative regulatory documents.
- Integration with public property and planning data sources.
- Source citations for regulatory assessments.
- Structured JSON outputs and schema validation.
- Automated AI evaluation and regression testing.
- Confidence indicators for uncertain assessments.
- Property comparison dashboards.
- Historical assessment tracking.
- Enhanced financial viability modelling.
- Agentic workflows for property due diligence.
- Model Context Protocol (MCP) integration.

## Author

Olamide Oladeru

Product Manager | PropTech | AI | Fintech | Digital Products

GroundTruth AI demonstrates my approach to combining domain knowledge, customer problem-solving, product strategy and hands-on technical development to build practical AI-powered products.

[LinkedIn](https://www.linkedin.com/in/oladeru-olamide/)

[GitHub](https://github.com/AmarisLight)

## Disclaimer

GroundTruth AI provides preliminary AI-generated property assessments for informational purposes only. It does not constitute legal, planning, financial, investment or building control advice.

Users should independently verify all findings with qualified professionals and relevant authorities before making property-related decisions.
