# European B2B E-Invoicing, SEPA ISO 20022, DATEV & KYB Automation Suite (MCP & n8n)

Production-ready **Model Context Protocol (MCP)** server configurations, **n8n** workflow templates, and REST API examples for deterministic European B2B finance, accounting, and counterparty KYB compliance on the **Apify Store** (`Silent Software B2B`).

All Actors run in isolated, stateless containers using **exact `BigInt` monetary arithmetic** (zero IEEE-754 floating-point rounding drift) and **XXE-hardened XML parsing**.

## Live Apify Store Actors (`PAY_PER_EVENT`)

| Actor | Supported EU / Global Standards | Output Artifacts | Apify Store Link |
| :--- | :--- | :--- | :--- |
| **EU E-Invoice, Peppol, XRechnung, KSeF & DATEV Converter** | Peppol BIS 3.0, XRechnung, UBL 2.1, UN/CEFACT CII, ZUGFeRD / Factur-X PDF/A-3, Polish **KSeF FA(2)/FA(3)**, Italian **FatturaPA** | EN 16931 JSON, **DATEV Buchungsstapel EXTF CSV** (`SKR03`/`SKR04`), Multi-sheet `.xlsx`, `.csv`, A4 `.pdf` | [Open on Apify Store](https://apify.com/demonstrable_jingle/eu-einvoice-peppol-validator) |
| **ISO 20022 CAMT.053 & MT940 Bank Statement to XLSX & DATEV** | SEPA **ISO 20022 CAMT.053** (`001.02`/`001.08`/`001.10`) & **SWIFT MT940** (`.sta`/`.mt940`) | `BigInt` Balance-Reconciled JSON, **DATEV Bank Buchungsstapel CSV**, `.xlsx`, `.csv` | [Open on Apify Store](https://apify.com/demonstrable_jingle/iso20022-camt053-mt940-parser) |
| **SEPA ISO 20022 pain.001 & pain.008 XML Validator & Builder** | SEPA Credit Transfer (**`pain.001.001.03/09`**) & Direct Debit (**`pain.008.001.02/08`**, `CORE`/`B2B`) | Bank-ready UTF-8 SEPA `.xml`, `CtrlSum` & `IBAN MOD-97` Audit JSON, `.xlsx`, `.csv` | [Open on Apify Store](https://apify.com/demonstrable_jingle/sepa-pain001-pain008-validator-builder) |
| **EU VIES VAT & GLEIF LEI Bulk KYB Compliance Verifier** | Official **EU Commission VIES REST API** (27 EU MS + `XI`) & Official **Global GLEIF LEI API v1** (ISO 17442 `MOD 97-10`) | Timestamped KYB JSON + Consultation ID + SHA-256 Digest, `.xlsx`, `.csv`, **A4 Audit Certificate `.pdf`** | [Open on Apify Store](https://apify.com/demonstrable_jingle/eu-vies-gleif-kyb-verifier) |
| **DACH & EU Website Impressum & Legal Entity Extractor** | Polite `robots.txt`-compliant DACH/EU `/impressum`, `/legal` & `schema.org` corporate disclosure extraction | Company Name, EU VAT / `USt-IdNr` Checksum, `HRB`/`HRA`/`FN`/`CHE`/`KRS`, `.xlsx`, `.csv` | [Open on Apify Store](https://apify.com/demonstrable_jingle/eu-impressum-legal-extractor) |

---

## End-to-End Autonomous CFO / ERP Pipeline

1. **Supplier Onboarding (KYB)**: Extract legal entity details from a vendor domain via `eu-impressum-legal-extractor` -> verify live VAT & LEI status and archive an A4 PDF audit certificate via `eu-vies-gleif-kyb-verifier`.
2. **Accounts Payable & Tax Compliance**: Validate incoming Peppol, XRechnung, ZUGFeRD, Polish KSeF, or Italian FatturaPA invoices via `eu-einvoice-peppol-validator` and export `DATEV_BUCHUNGSSTAPEL.csv` (`SKR03` / `SKR04`).
3. **SEPA Treasury Execution**: Feed validated invoices directly into `sepa-pain001-pain008-validator-builder` to generate bank-ready `pain.001.001.09` XML batches.
4. **Bank Reconciliation**: Parse daily `CAMT.053` or `MT940` bank statements via `iso20022-camt053-mt940-parser` with exact `BigInt` opening/closing balance verification and `DATEV_BANK_BUCHUNGSSTAPEL.csv`.

---

## 1. AI Agent / MCP Setup (Claude Desktop, Cursor, Windsurf)

Copy [`mcp/claude_desktop_config.json`](./mcp/claude_desktop_config.json) into your MCP client configuration to expose all 5 B2B tools to your AI assistant:

```json
{
  "mcpServers": {
    "silent-software-eu-b2b-suite": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "demonstrable_jingle/eu-einvoice-peppol-validator,demonstrable_jingle/iso20022-camt053-mt940-parser,demonstrable_jingle/sepa-pain001-pain008-validator-builder,demonstrable_jingle/eu-vies-gleif-kyb-verifier,demonstrable_jingle/eu-impressum-legal-extractor"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## 2. Ready-to-Import n8n Workflows

- [`n8n/einvoice-to-sepa-pain001-and-datev.workflow.json`](./n8n/einvoice-to-sepa-pain001-and-datev.workflow.json) - Validates incoming EU e-invoices, exports DATEV `EXTF` CSV, and builds a SEPA `pain.001` bank batch.
- [`n8n/vendor-impressum-to-vies-gleif-kyb.workflow.json`](./n8n/vendor-impressum-to-vies-gleif-kyb.workflow.json) - Extracts vendor `/impressum` corporate disclosures and verifies live EU VIES VAT + Global GLEIF LEI status with an A4 PDF certificate.

## 3. Synchronous REST API Quickstart (cURL)

```bash
# Verify Counterparty LEI & EU VAT with Official Registry Audit Hash
curl -X POST "https://api.apify.com/v2/acts/demonstrable_jingle~eu-vies-gleif-kyb-verifier/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entities": [{"referenceId": "kyb-01", "companyName": "Ubisecure Oy", "lei": "529900T8BM49AURSDO55", "countryCode": "FI"}], "renderPdf": true}'

# Build Bank-Ready SEPA pain.001.001.09 XML from JSON
curl -X POST "https://api.apify.com/v2/acts/demonstrable_jingle~sepa-pain001-pain008-validator-builder/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"buildOrders": [{"id": "payout-1", "messageType": "PAIN_001", "initiatorName": "Acme GmbH", "initiatorIban": "DE89370400440532013000", "transactions": [{"endToEndId": "INV-1", "amount": "250.00", "counterpartyName": "Baltic Supply UAB", "counterpartyIban": "LT121000011101001000"}]}]}'
```

## License

Integration templates and workflow JSON blueprints in this repository are released under the MIT License.
