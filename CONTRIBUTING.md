# Contributing Data Corrections (Woodworking & Residential Building Codes)

Thank you for helping improve the accuracy of ClearToolHub's public reference datasets.

## Verification Standard

Every proposed correction or addition must cite a primary, verifiable reference:
- Cite exact code edition & section (e.g., IRC 2024 R507.6, OBC Part 9.8, UK Approved Doc K, NZS 3604 Table 7.1) or USDA/AWC/ANSI material datasheet.

Submissions based solely on unverified rumors, scraped commercial copy, or AI-generated guesses
cannot be merged.

## How to Submit a Correction

1. **Fastest option (no Git required):** Open a structured **Data Correction** issue in this repository's Issues tab.
2. **Pull request:** Fork the repository, describe the primary source citation in your PR description, and run:
   ```bash
   npm test
   ```
   to verify JSON schema integrity and CSV parity before opening the PR.

## Review Cadence

Verified corrections are folded back into the upstream ClearToolHub workbench database and reflected
in the next scheduled dataset snapshot.
