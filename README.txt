How to run:
1) Double-click run.bat
2) Or double-click index.html

Real-exam resource mode (strict):
- The page does not auto-load any built-in pack.
- You must import your own real CET-6 JSON pack before training starts.
- Allowed year range: current year - 6 to current year.

Required meta fields:
- meta.sourceType must be "cet6-real-exam"
- meta.realExamDeclaration must be true
- meta.sources must be non-empty and verifiable
- Every question item must include sourceId linked to meta.sources

Template and source report:
1) Use real-exam-pack-template.json as the schema template.
2) Fill all placeholder fields with real exam data and verifiable evidence.
3) Keep a concise source report in sources-report.txt.
4) Import the JSON file in Overview.

Validation notes:
- Placeholder text such as "请填写" and "请替换" will be rejected.
- Old open-source summary packs no longer pass validation.

Features after importing a valid real-exam pack:
- Listening practice (speech playback + quiz scoring)
- Writing practice (prompt + timer + word count + save/export)
- Reading practice (passage + quiz scoring)
- Translation practice (keyword scoring + sample answer)
- Local progress dashboard (saved in browser localStorage)
