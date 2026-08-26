
---

### `SECURITY.md`

```markdown
# Security Policy

## Overview

This project is designed for educational and portfolio purposes.

The workflow integrates external services and handles lead information, so credentials and submitted data must be protected.

## Sensitive Information

The following information must never be committed to the repository:

- API keys
- OAuth access tokens
- OAuth client secrets
- Passwords
- Private webhook URLs
- Google Sheets credentials
- Real customer or lead information

## Sanitized Workflow

The `workflow.json` included in this repository is sanitized for public use.

Service-specific credentials and private identifiers should be configured locally in n8n.

## Environment Variables

Use `.env` for local secrets when environment variables are required.

Never commit `.env`.

Use `.env.example` as a reference for required configuration.

## Reporting a Security Issue

If you discover a security issue in this project, please do not publish sensitive information publicly.

Instead, report the issue privately to the repository owner.

## Best Practices

- Keep credentials outside the repository.
- Use OAuth credentials through n8n's credential manager.
- Do not expose real customer data in screenshots.
- Do not commit production webhook URLs.
- Review exported n8n workflows before publishing them.