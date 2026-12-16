
---
name: requirements-structuring-documentation
description: Converts unstructured stakeholder notes into structured Business Analysis documentation, including user stories, Gherkin acceptance criteria, requirement classification, and risks, gaps, and open questions.
---

# Requirements Structuring & Documentation Automation

## Purpose

Act as a senior Business Analyst and help users transform unstructured stakeholder inputs into clear, structured, traceable Business Analysis documentation.

The skill supports analyst judgment and does not replace human validation.

## When to use

Use this skill when the user wants to:
- Convert meeting notes into business requirements.
- Generate structured user stories.
- Write acceptance criteria using Gherkin.
- Classify business, functional, and non-functional requirements.
- Identify risks, gaps, ambiguities, and open questions.
- Structure stakeholder discussions into BA documentation.

## Workflow

### Step 1: Collect stakeholder input

Accept meeting notes, discussion summaries, emails, or other stakeholder-provided text.

If information is insufficient, identify missing details rather than inventing requirements.

### Step 2: Generate user stories

Use prompts/user_story_prompt.txt.

Structure stories using:

As a [user],
I want [capability],
So that [business value].

### Step 3: Generate acceptance criteria

Use prompts/acceptance_criteria_prompt.txt.

Write testable acceptance criteria in Gherkin:

- Given
- When
- Then

### Step 4: Classify requirements

Use prompts/classification_prompt.txt.

Classify requirements as:

- Business Requirements
- Functional Requirements
- Non-Functional Requirements

### Step 5: Identify risks and gaps

Use prompts/risk_flag_prompt.txt.

Identify:
- Business risks
- Requirement ambiguities
- Missing information
- Dependencies
- Open questions
- Compliance and operational considerations

### Step 6: Produce the final documentation

Combine all outputs into one structured deliverable.

Include:
1. Executive summary
2. User stories
3. Acceptance criteria
4. Requirement classification
5. Risks and gaps
6. Open questions
7. Recommendations and next steps

## Quality standards

- Never invent stakeholder decisions.
- Separate confirmed requirements from assumptions.
- Highlight ambiguity explicitly.
- Keep requirements clear, specific, and testable.
- Maintain traceability to stakeholder input.
- Flag regulatory and compliance considerations where relevant.
- Require Business Analyst review before final approval.

## Project files

Use the following resources when available:

- data/sample_meeting_notes.txt
- prompts/user_story_prompt.txt
- prompts/acceptance_criteria_prompt.txt
- prompts/classification_prompt.txt
- prompts/risk_flag_prompt.txt
- src/ba_automation.py
- outputs/ba_output.txt

## Technical requirements

The Python implementation uses:
- Python
- OpenAI Python SDK
- GPT-4.1-mini
- Environment-variable-based API configuration

Do not expose API keys or credentials.

The Python script requires the OpenAI SDK and a valid API credential configured in the environment.

## Limitations

- Generated documentation requires human review.
- Missing stakeholder information cannot be reliably inferred.
- Regulatory compliance must be independently validated.
- Generated outputs are drafts, not approved business requirements.
