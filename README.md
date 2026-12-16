# AIAA4051 Project 6 Report

This repository contains the LaTeX source for the team's shared Overleaf report.

## Files

- \`main.tex\`: report source and TikZ figures.
- \`reference.bib\`: BibTeX bibliography.
- \`neurips_2026_for_aiaa4051.sty\`: course-supplied style file.
- \`AIAA4051_Project6_Overleaf_v3_working.zip\`: archived Overleaf package snapshot; the root source files are the files to maintain.

## Overleaf / GitHub workflow

The shared Overleaf project is the collaborative editing workspace. Use Overleaf's GitHub Sync to pull reviewed changes from this repository and push subsequent team edits. Proposed report revisions are made on branches and submitted as pull requests; merge only after the team reviews the PDF in Overleaf.

Compile with pdfLaTeX and BibTeX. The report is designed to remain within the course eight-page limit, including references. Keep the course-supplied style file unchanged unless the course explicitly requires otherwise.

## Submission checks

- Replace the student-ID and individual-contribution placeholders in \`main.tex\` after all members confirm the details.
- Verify any additional training-resource records supplied by the original model owners. The current report distinguishes recorded GPU facts from missing Repair GPU-hours.
- Per-call prompt/completion token lengths and matched branch latency are not present in the published aggregate logs; do not infer actual token consumption from the 128-token generation cap.
- Confirm the AI-use disclosure against the current course policy and review all claims as a team.

## Data protection

Do not add protected test JSONL rows, row-level prompts, hidden labels, or private model assets to this public report repository. The report uses aggregate results and case-study descriptions from the authorized project archive; confirm the intended publication audience before sharing the final report.
