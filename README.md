# CET-6 Real Exam Trainer

Offline CET-6 practice app with strict real-exam pack validation. Runs locally from index.html with no server required.

## Highlights
- Strict real-exam pack validation (sourceType, realExamDeclaration, meta.sources, sourceId linkage)
- Rejects placeholder text to prevent non-real materials
- No built-in pack auto-load; import is required
- Modules: listening, reading, writing, translation
- Local progress stored in browser localStorage

## Quick Start
1) Double-click run.bat
2) Or open index.html directly in a browser

## Real Exam Pack Requirements (Strict)
Your JSON must include:
- meta.sourceType = "cet6-real-exam"
- meta.realExamDeclaration = true
- meta.sources = non-empty and verifiable
- Each item must include sourceId linked to meta.sources
- Placeholder text like "请填写" or "请替换" is rejected

## Templates
- real-exam-pack-template.json
- sources-report.txt

## Project Structure
- index.html: app UI + logic
- run.bat: open app in browser
- real-exam-pack-template.json: strict schema template
- sources-report.txt: evidence report template
- proof-pack/: submission evidence pack

## Evidence Pack
See proof-pack/ for submission materials.

## License
No license specified.
