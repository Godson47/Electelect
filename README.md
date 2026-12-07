# Naija Presidential Audition 2027

A responsive, non-partisan, no-login civic information prototype for exploring the Nigerian presidential candidate field, viewing source-linked profile notes, and preparing public questions.

## Deployment
This is a self-contained static site. Vercel serves `index.html` directly; no package installation or build command is required. The connected GitHub repository is `Godson47/Electelect`.

## Run locally
With Python 3 installed, run `python -m http.server 8000` from the repository root, then visit `http://localhost:8000`.

## Features
- Responsive dark-green civic interface
- Candidate directory with search and party filter
- Profile modal with sourced notes and official source links
- Browser speech-to-text question entry where supported
- Public-source links for INEC, DMO, NBS, Budget Office and World Bank
- Explicit disclosure that the AI panel is not yet connected and does not fabricate candidate answers

## Evidence and limitations
Candidate list names and selected details are based on the INEC list published 31 October 2026: https://www.inecnigeria.org/documents/uploads/2026/10/b5af9099-864c-4d5e-924d-e1a2c771c529-final-list-presidential.pdf. Recheck INEC's current list and election calendar before relying on the site. Some names/ages/qualifications are transcribed from the reviewed list and should be re-verified before republication. Several profile dossiers are incomplete; this is not a comprehensive performance scorecard or endorsement. The public question desk is local-only and has no production AI provider or backend.

## Editorial standards
Use primary sources where possible; distinguish verified facts, campaign claims, allegations and court findings. Comparisons should state their time period, definition, coverage and limitations. No single indicator is a full measure of governance quality.
