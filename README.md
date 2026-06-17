# Sender Risk Analyzer

> Email sender trust scoring for automation security

## What it does

Scores email senders before processing their content. Prevents job-scraper spam, phishing, and domain-spoofing attacks from reaching the LLM parser.

## Scoring signals

| Signal | Description |
|--------|-------------|
| Domain whitelist | Known legitimate job portals (stepstone.de, linkedin.com, xing.de, …) |
| Levenshtein distance | Detects typosquatting: `linkedln.com`, `stepst0ne.de` |
| Disposable domains | Blocks temporary email services |
| TLD patterns | Flags unusual TLDs for job context |
| Subdomain depth | Deep subdomains often indicate phishing infrastructure |

## Risk levels

- `low` — whitelist match or trusted domain → process normally
- `medium` — unknown domain → process with flag
- `high` — typosquatting or disposable → quarantine, do not process

## Levenshtein check

```js
function levenshtein(a, b) { /* ... */ }
const distance = levenshtein(senderDomain, knownDomain);
if (distance > 0 && distance <= 2) risk = 'high'; // 1-2 char difference = suspicious
```

## Stack

`n8n` · `JavaScript` · `PostgreSQL`

## Status

Production — active on Gmail and mail.de pipelines
