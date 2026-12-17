<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

# Résumé shortlist

<img src="https://img.shields.io/badge/type-case_study-a371f7?style=flat-square&labelColor=0d1117" alt="type: case study">

> [!NOTE]
> This repository is a case study. The code belongs to the organization where it was built; here you'll find scope, architecture and lessons learned, using fictitious data.

## The problem

Screening many résumés and building the presentation for the hiring manager was manual and slow, and every process came out in a different format.

## The solution

- The recruiter enters the manager, job and posting, and reviews the job criteria, one per line
- Reads résumés as text-based PDF, DOCX and TXT, and warns when a scanned PDF needs OCR
- Runs a preliminary fit check by looking for each criterion in the text
- Builds one Excel file and one PDF per process, sharing the same base name: cover, job summary, executive summary, profile and interview questions per candidate, and a suggested note to the manager
- Nothing is sent automatically: the recruiter reviews and decides

## How it works

```mermaid
flowchart LR
  A[Résumés PDF/DOCX/TXT] --> B[Text extraction]
  C[Job criteria] --> D[Preliminary fit]
  B --> D
  D --> E[Shortlist Excel]
  D --> F[Presentation PDF]
  E --> G{{Recruiter decides}}
  F --> G
```

## Results

- Standardized material across every process
- Less time spent building presentations for the manager
- The decision stays with the recruiter, with the analysis limits made explicit

## Privacy and LGPD

Runs locally on the recruiter's computer. History and logs stay on the machine, and no résumé is sent anywhere. Missing information in a résumé is flagged, never assumed.

## Screens (fictitious data)

<img src="docs/01-app.png" width="100%" alt="App screen: job, criteria and résumés">

<sub>App screen: job, criteria and résumés</sub>

<img src="docs/02-pdf.png" width="100%" alt="Presentation PDF page for one candidate">

<sub>Presentation PDF page for one candidate</sub>

## Stack

`Python` · `Desktop app` · `Excel` · `PDF`
