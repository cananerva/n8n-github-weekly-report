# n8n GitHub Weekly Report

An n8n workflow that summarizes a GitHub user's weekly commit activity and emails it every Monday morning.

![Workflow](docs/workflow.png)

> **Language note:** The README is in English. The workflow's node names, setting names, code comments and the report email are in Turkish.

## How it works

The workflow runs on Mondays at 09:00 and covers the previous week, Monday to Sunday. It gets the user's public repositories from the GitHub REST API, skips those not updated in the last two weeks, and fetches the commits of the rest. Two weeks of data are fetched so the report can compare the week with the one before.

The email shows the total number of commits, the change from the previous week, the breakdown by day and by repository, and the last ten commits. If a repository cannot be read, the report is still sent with a warning at the top.

Sample report with example data. The sections are commits by day (Günlere göre), commits by repository (Repolara göre) and latest commits (Son commitler):

![Sample report](docs/ornek-rapor.png)

## Setup

With Docker:

```bash
docker compose up -d
```

Open `http://localhost:5678`, create an account, open a new workflow and use **Import from File** to import `workflow.json`. If you already run n8n, importing the file is enough. The workflow was tested end to end on n8n 2.50.20 against mock services.

**Email:** Create an SMTP credential in n8n and select it in the **E-posta Gönder** node. For Gmail, use `smtp.gmail.com`, port `465` with SSL, and an app password from your Google account instead of your normal password.

Fill in the **Ayarlar** (Settings) node and publish the workflow.

## Settings

| Field | Description |
| --- | --- |
| `githubKullanici` | GitHub username to report on |
| `gonderenEposta` | Sender address of the SMTP account |
| `aliciEposta` | Address that receives the report |

## Limitations

No token is used, so only public repositories are visible and GitHub's unauthenticated rate limit applies. Only commits on the default branch are counted. The workflow reads up to 100 repositories and 100 commits per repository over two weeks; the report says so when the commit limit is reached.

Tokens and passwords are stored in n8n credentials and are not part of `workflow.json`. Before pushing a re-exported workflow, clear any personal values from the **Ayarlar** node.
