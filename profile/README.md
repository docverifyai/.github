# DocVerify

**Catch AI hallucinations before your customers do.**

DocVerify is a REST API that verifies AI-generated outputs against source documents. It takes a source document (PDF, DOCX, or text) and an AI-generated summary, extraction, or analysis — then returns a claim-by-claim accuracy report with verdicts, evidence citations, and confidence scores.

### How it works

```
Source Document  +  AI Output  →  DocVerify API  →  Claim-level Accuracy Report
(contract, report)  (summary, extraction)           (verdicts, evidence, scores)
```

### SDKs

| Language | Package | Install |
|----------|---------|---------|
| Python | [docverify-python](https://github.com/docverifyai/docverify-python) | `pip install docverify` |
| JavaScript | [docverify-js](https://github.com/docverifyai/docverify-js) | `npm install docverify` |

### Quick example

```python
from docverify import DocVerifyClient

client = DocVerifyClient(api_key="dv_...")

result = client.verify(
    source="The agreement terminates after 60 days written notice.",
    ai_output="The termination clause requires 90 days notice.",
    domain="legal",
)

# result.verdict → "MAJOR_ISSUES"
# result.claims[0].verdict → "CONTRADICTED"
# result.claims[0].evidence.source_text → "terminates after 60 days written notice"
```

### Built for

- **Legal tech** — AI contract review and summarization
- **Fintech** — AI data extraction from SEC filings
- **Healthcare** — Medical record summarization
- **Any team** shipping AI that processes documents

### Links

- [API Documentation](https://docs.docverify.dev)
- [Python SDK](https://github.com/docverifyai/docverify-python)
- [JavaScript SDK](https://github.com/docverifyai/docverify-js)
