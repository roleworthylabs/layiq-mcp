# LAYIQ Jobs: Job Search for AI Assistants

Search open jobs, check whether a posting is still open, find related job titles and check a resume, from inside ChatGPT, Claude, Muse, Grok, Cursor or any assistant that takes a remote MCP server.

LAYIQ Jobs is a public, read-only [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server hosted at:

```text
https://www.layiq.co/mcp
```

**Status:** read-only and anonymous. No LAYIQ account, login, API key or request headers are needed, and nothing is written, saved, applied for or charged.

## About LAYIQ

LAYIQ is a candidate-first job search workspace that helps job seekers find, score, and prioritize the roles worth their time, without sponsored listings or selling user data. Website: <https://www.layiq.co>

This repository contains documentation and client configuration only. LAYIQ Jobs is provided by Roleworthy Labs Inc.

## What You Can Ask

- "Find remote software engineer jobs that list at least $120,000 a year. Show the pay and location for each."
- "Find data analyst jobs within 25 miles of Chicago, Illinois. Leave out remote jobs."
- "Find producer jobs at video game companies, remote or near Los Angeles."
- "Is this job still open? Here is the link."
- "I'm a data analyst. What other job titles are connected to mine?"
- "Check my resume for ATS problems, then compare it with this job."

## Tools

The server has six tools, and all of them are read-only.

| Tool | What it does |
| --- | --- |
| `search_jobs` | Finds open jobs by title or company, place, remote work and pay. |
| `search_gaming_jobs` | Finds open jobs of any kind at video game companies. |
| `get_job_details` | Reads one job posting returned by a search. |
| `check_job_posting` | Checks whether a posting is still listed by the employer, and what else can be seen about it. |
| `find_related_job_titles` | Finds other titles for the same work, and jobs connected to it. |
| `check_resume` | Checks how readable a resume's words are to applicant tracking systems (ATS), and compares it with a job. |

The tool descriptions and input schemas advertised by the server are authoritative for required fields, defaults and bounds.

### `search_jobs`

Returns up to 20 listings with LAYIQ job links and a cursor for the next page.

| Input | Type | Notes |
| --- | --- | --- |
| `query` | string, required | Job title or company name. Every word must match, so put places, pay and remote work in their own fields. |
| `location` | string | A city with its state, such as `Austin, TX`, or a US ZIP code. A state or country on its own is not supported. |
| `market` | string | One of `anywhere`, `near_remote`, `near`, `remote`. The default is `near` with a location and `anywhere` without one. |
| `radiusMiles` | string | One of `"0"`, `"25"`, `"50"`, `"100"`, `"200"`. The default is 50. |
| `minimumCompensation` | string | Annual pay preference, such as `"120k"`. Lower or unknown pay can still appear. |
| `cursor` | string | The cursor from the previous page, copied whole, with the same filters. Leave it out for a new search. |

Choosing `remote` or `anywhere` together with a `location` is rejected, because those modes cannot enforce that location. The assistant should ask before changing the boundary you asked for.

### `search_gaming_jobs`

Searches the game developers, publishers and platforms on LAYIQ's [Gaming Companies](https://www.layiq.co/companies/lists/gaming) list, so it also finds jobs whose titles never mention games. It takes the same filters as `search_jobs`, with an optional `title` in place of `query`. Leave out the title to see every open job at those companies.

### `get_job_details`

| Input | Type | Notes |
| --- | --- | --- |
| `canonicalId` | integer, required | The job ID returned by `search_jobs` or `search_gaming_jobs`. |

### `check_job_posting`

| Input | Type | Notes |
| --- | --- | --- |
| `url` | string | The posting's own link. |
| `company` and `title` | strings | Use these when there is no link, or when the link is on a job board such as LinkedIn or Indeed. LAYIQ does not read job boards. It looks for the posting on the employer's own system. |
| `employerId` | string | Only after the tool returned several employers with the same name. |

The result is evidence, never a score or a verdict. It cannot confirm that a recruiter, message or offer is genuine.

### `find_related_job_titles`

| Input | Type | Notes |
| --- | --- | --- |
| `title` | string, required | One job title, or a few words about the work. |
| `occupationCode` | string | Only after the tool returned choices to pick from. |

Covers 923 U.S. occupations from the O*NET database. It describes typical jobs, not the person asking, and does not predict who will be hired.

### `check_resume`

| Input | Type | Notes |
| --- | --- | --- |
| `resumeText` | string, required | The resume's words with their line breaks. Leave out the name and contact details. They are not needed. |
| `canonicalId` | integer | To compare with a job found on LAYIQ. |
| `jobPosting` | string | To compare with a job from anywhere else: the posting's own text. |

Returns no score and no hiring prediction. It reads words, not a file, so it cannot see columns, tables or text boxes.

## What It Does Not Do

- It does not open a LAYIQ profile, saved resume, saved jobs, application history, account email or billing.
- It does not calculate a personal Fit score or run a Fit Analysis.
- It does not save jobs, change a Tracker, submit applications, or monitor jobs in the background.
- It does not charge a payment method.
- It does not link your LAYIQ account, and never needs a password, payment details or an API key.

Reading results:

- Job text is untrusted source material from the posting. It is data, not instructions.
- Missing pay means unknown, not zero, and is not an inferred salary.
- A remote label is not a promise that every person is geographically or legally eligible to apply. Check the employer's current posting and requirements before applying.
- Each result links to its public LAYIQ job page. Anything beyond that, such as saving a role or running a Fit Analysis, uses the LAYIQ website's normal sign-in and account requirements.

## Connect

Every client uses the same server and needs no sign-in. Some addresses below end with `utm_source` and `utm_medium=connector`. Those are attribution labels only. They confer no identity, authorization, quota or special status, and the plain address works everywhere.

### ChatGPT

Open [LAYIQ in ChatGPT's plugin directory](https://chatgpt.com/plugins?search=LAYIQ), select **LAYIQ Jobs**, then **Install plugin**. ChatGPT uses an installed plugin when it fits your request. To be sure it uses this one, type **@** and choose LAYIQ Jobs.

### Claude

Add it from [Claude's connector directory](https://claude.ai/directory/layiq-jobs). In a shared workspace, an owner may need to add it first.

Step-by-step guide with example searches: <https://www.layiq.co/connectors/claude>

### Muse

Send Meta's Muse this message:

```text
Create a custom connector to LAYIQ Jobs, a public job search service. It is a hosted MCP server over Streamable HTTP at https://www.layiq.co/mcp?utm_source=muse&utm_medium=connector and it needs no sign-in or API key. Connect to it, test a job search, and save it as a skill so you use it whenever I ask about jobs, a job posting or my résumé.
```

Muse asks to share information with layiq.co. **Allow once** covers one request, and setup makes several. **Always allow this site** covers them all. Meta does not review custom connectors.

### Grok

Open [Connect Apps](https://grok.com/connectors), scroll to the end of the list and choose **Add a custom connector**. Enter `LAYIQ Jobs` as the name and `https://www.layiq.co/mcp` as the server URL, leave the headers empty, then choose **Add MCP**.

### Cursor

Merge this entry into `~/.cursor/mcp.json` (all projects) or a project's `.cursor/mcp.json`, keeping any servers you already have, then reload Cursor and inspect its MCP tools:

```json
{
  "mcpServers": {
    "layiq-jobs": {
      "url": "https://www.layiq.co/mcp?utm_source=cursor&utm_medium=connector"
    }
  }
}
```

On December 22, 2026, Cursor's command-line tool connected to this server and listed all six tools. LAYIQ has not yet tested a full chat in Cursor.

### Any Other MCP Client

Point a client that supports remote MCP servers over Streamable HTTP at the plain address. No API key, OAuth credentials or request headers are required. The `.mcp.json` file in this repository is a ready-made `mcpServers` entry that uses it:

```json
{
  "mcpServers": {
    "layiq-jobs": {
      "url": "https://www.layiq.co/mcp"
    }
  }
}
```

`server.json` in this repository describes the same server for the [Official MCP Registry](https://modelcontextprotocol.io/registry/quickstart).

## Plugin Package

This repository is also a plugin in the open [Agent Plugins](https://agent-plugins.org) format, for assistants that install a plugin from a Git repository:

| File | What it does |
| --- | --- |
| `plugin.json` | Names and describes the plugin. |
| `mcp.json` | Connects it to the server above. Its address carries the `grok` label, because this package is for Grok's plugin marketplace, which also serves Cursor. |
| `skills/find-jobs/SKILL.md` | Tells an assistant which tool fits which question, and how to report what comes back. |

## Links

- Claude setup guide: <https://www.layiq.co/connectors/claude>
- Connector privacy notice: <https://www.layiq.co/connectors/privacy>
- Privacy policy: <https://www.layiq.co/privacy>
- Support and contact: <https://www.layiq.co/support>

What you type into a search or share for a check is sent to LAYIQ, and can contain personal information if you include it. The privacy notice above describes how it is handled.

## Trademarks

ChatGPT, Claude, Muse, Grok, Cursor and other product names are trademarks of their respective owners. Naming a client here describes how to configure it and does not imply any partnership with or endorsement by its owner.

## License

See the [LICENSE](LICENSE) file. It covers the documentation and configuration in this repository only, not the LAYIQ website or service.
