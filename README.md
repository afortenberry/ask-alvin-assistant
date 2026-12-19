# Ask about Alvin: GenAI portfolio assistant

A chat assistant on [alvinfortenberry.com](https://alvinfortenberry.com) that answers recruiters' questions about my experience, skills, certifications and projects. It answers **only** from a curated profile of my resume, and when it can't answer, it offers a conversation with me instead of guessing.

**Try it:** open the site and click **✨ Ask about Alvin**.

## Architecture

```
Browser chat widget (alvinfortenberry.com)
        │  POST /ask  { text, history }
        ▼
API Gateway HTTP API ── CORS locked to my domain · 1 req/s, burst 3
        │
        ▼
Lambda (Python 3.13) ── system prompt + profile (knowledge.md)
        │  Converse API
        ▼
Amazon Bedrock (Nova Lite, cross-region inference profile)
        │
        └──▶ CloudWatch Logs (token usage per request, 7-day retention)
```

| Piece | Why |
|---|---|
| **Grounding** | The whole profile (~2K tokens) goes in the system prompt. For a small, fixed knowledge base this is simpler and cheaper than a vector database or RAG pipeline. |
| **Fallback** | Anything not in the profile (salary, personal questions, unknowns) returns a fixed reply inviting a call via LinkedIn. No hallucinated answers. |
| **Guardrails** | Prompt rules block private details and ignore prompt-injection attempts. The code strips history to valid, short, alternating turns and caps input at 400 characters. |
| **Least-privilege IAM** | The Lambda can call `bedrock:InvokeModel` on one model only and write to its own log group. |
| **Cost control** | Small model, 350 max output tokens, temperature 0.2, API throttling, and Bedrock errors fail safely to the fallback reply. |
| **Terraform** | 9 resources deploy and tear down with one command. Terraform zips the Lambda code itself. |

## Cost

About **$0.0002 per question** (Nova Lite: $0.06 per million input tokens, $0.24 per million output tokens). 1,000 questions cost about 20¢. Lambda and API Gateway are pennies or free at this volume.

## Run it

```powershell
cd infra
terraform init
terraform apply      # type yes; prints ask_api_url
```

Test it:

```powershell
curl.exe -X POST <ask_api_url> -H "Content-Type: application/json" -d '{\"text\":\"Is Alvin AWS certified?\"}'
```

Tests (no AWS needed, Bedrock is mocked):

```powershell
python -m unittest discover -s tests
```

## Files

- `src/knowledge.md`: the profile the assistant is allowed to use
- `src/assistant.py`: Lambda handler, system prompt, input and history validation
- `tests/test_assistant.py`: grounding, fallback, input limits and privacy checks
- `infra/`: Terraform for Lambda, IAM, API Gateway and logs
