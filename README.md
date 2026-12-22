# RowCite — Pre-Build Smoke Test & Concierge Kit

Everything needed to run the 5-day WTP smoke test and fulfill your first $49 concierge pilot without building a full SaaS backend first.

## Files
- `index.html` — Single-page interactive smoke test with a 3-tier Stripe checkout click gate (`$49` Pilot, `$49/mo` Starter, `$149/mo` vCISO Multi-Client).
- `public/rowcite-sig-lite-sample.xlsx` — Verified 2-tab SIG Lite sample workbook with live `=COUNTIF` formulas and real `Yes,No,N/A,Partial` Excel Data Validation dropdowns.
- `concierge_fill.py` — Local Python CLI to fulfill customer workbooks in place with zero broken dropdowns, verbatim quote verification, and strict abstain flags.
- `PLAYBOOK_FIRST_CUSTOMER.md` — 5-day execution plan, LinkedIn targeting filters, 45-sec Loom script, and scoreboard.

## Quickstart: Fulfilling a Customer Workbook

1. **Inspect the buyer's raw workbook first** (lists tabs, columns, formulas, and dropdown rules):
   ```bash
   python3 concierge_fill.py --workbook public/rowcite-sig-lite-sample.xlsx --inspect
   ```

2. **Test offline with `--provider dry-run`** (verifies mapping and leaves formulas intact):
   ```bash
   python3 concierge_fill.py \
     --workbook public/rowcite-sig-lite-sample.xlsx \
     --sheet "SIG Lite Controls" \
     --question-col B --answer-col C --comment-col D --status-col E \
     --output /tmp/test_out.xlsx \
     --provider dry-run
   ```

3. **Run live against a client's policy folder** (`.pdf`, `.docx`, `.md`, `.txt`):
   ```bash
   export GEMINI_API_KEY="your-key"
   python3 concierge_fill.py \
     --workbook client_sig_lite.xlsx \
     --policies ./client_policies \
     --sheet "SIG Lite Controls" \
     --question-col B --answer-col C --comment-col D \
     --output filled_client_sig_lite.xlsx \
     --provider gemini
   ```
   *(Switch `--provider anthropic` with `ANTHROPIC_API_KEY` if you prefer Claude Haiku.)*

4. **Final QA before sending to the customer:** Open the output file in Microsoft Excel and run **Data → Data Validation → Circle Invalid Data**. Confirm **0 red circles**, intact formulas, and send back alongside the `.audit.json` lineage report.
