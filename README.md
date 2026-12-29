# LAYIQ Jobs: Job Search for AI Assistants

Search open jobs, see which ones fit your work history, check whether a posting is still open, find related job titles and check a resume, from inside ChatGPT, Claude, Muse, Grok, Cursor or any assistant that takes a remote MCP server.

LAYIQ Jobs is a public, read-only [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server hosted at:

```text
https://www.layiq.co/mcp
```

**Status:** read-only and anonymous. No LAYIQ account, login, API key or request headers are needed, and nothing is written, saved, applied for or charged.

## About LAYIQ

LAYIQ is a candidate-first job search workspace that helps job seekers find, score, and prioritize the roles worth their time, without sponsored listings or selling user data. Website: <https://www.layiq.co>

This repository contains documentation and client configuration only. LAYIQ Jobs is provided by Roleworthy Labs Inc.

## What You Can Ask

- "Find remote software engineer jobs, ideally $120,000 a year or more. Show the pay and location for each."
- "Find data analyst jobs within 25 miles of Chicago, Illinois. Leave out remote jobs."
- "Find warehouse jobs near Dallas from this week, at least $20 an hour."
- "Show me any remote jobs that pay over $80,000 a year."
- "Find producer jobs at video game companies, remote or near Los Angeles."
- "What job would be good for me? Here is my resume."
- "Is this job still open? Here is the link."
- "I'm a data analyst. What other job titles are connected to mine?"
- "Check my resume for ATS problems, then compare it with this job."

## Tools

The server has seven tools, and all of them are read-only.

| Tool | Label | What it does |
| --- | --- | --- |
| `search_jobs` | Read | Finds open jobs by title or company, place, remote work and pay. |
| `search_gaming_jobs` | Read | Finds open jobs of any kind at video game companies. |
| `find_jobs_that_fit` | Read | Compares open jobs with the work history someone shares, and shows the closest with an Estimated Fit. |
| `get_job_details` | Read | Reads one job posting returned by a search. |
| `check_job_posting` | Read | Checks whether a posting is still listed by the employer, and what else can be seen about it. |
| `find_related_job_titles` | Read | Finds other titles for the same work, and jobs connected to it. |
| `check_resume` | Read | Checks how readable a resume's words are to applicant tracking systems (ATS), and compares it with a job. |

- **Labels:** every tool only reads. None is a Write tool, and none is Sensitive, because no tool creates, changes or deletes anything, sends a message or makes a purchase.
- **Permissions:** none. There is no account, sign-in, scope or key.
- **Side effects:** none on a LAYIQ account, a posting or an employer. To check a posting, LAYIQ may open its public page or the employer's hiring system. Any call can be repeated safely.

The tool descriptions and schemas advertised by the server are authoritative for required fields, defaults and bounds. Each result comes as structured content, with the same JSON as text.

### `search_jobs`

Returns up to 20 listings with LAYIQ job links and a cursor for the next page.

| Input | Type | Notes |
| --- | --- | --- |
| `query` | string | Job title or company name. Every word must match, so put places, pay and remote work in their own fields. Leave it out to see every kind of job. |
| `location` | string | A city with its state, such as `Austin, TX`, a US ZIP code, or a whole US state, such as `Texas`. Most large cities work without their state, such as `Chicago`, and so do everyday names such as `NYC` and `Twin Cities`. A name several cities share, such as `Portland` or `Columbus`, needs its state. `New York` on its own means the city, so use `NY` for the state. `Washington` on its own means the state, so use `Washington, DC` for the capital. `United States` searches everywhere, because LAYIQ lists only U.S. jobs. Other countries are not supported. |
| `market` | string | One of `anywhere`, `near_remote`, `near`, `remote`. The default is `near` with a location and `anywhere` without one. |
| `radiusMiles` | string | One of `"0"`, `"25"`, `"50"`, `"100"`, `"200"`. The default is 50. Not used for a whole state. |
| `minimumCompensation` | string | Pay preference, such as `"120k"` or `"$20 an hour"`. Pay by the hour, day, week or month counts as a full-time year. Lower or unknown pay can still appear. |
| `postedWithinDays` | string | One of `"1"`, `"3"`, `"7"`, `"14"`, `"30"`. Only jobs posted in that time; `"1"` is today and yesterday. Leave it out for any date. |
| `excludeJobIds` | array of integers | `canonicalId` of jobs to leave out because the person has already seen them, up to 500. For a search repeated every day. |
| `cursor` | string | The cursor from the previous page, copied whole, with the same filters. Leave it out for a new search. |

LAYIQ can't limit remote jobs to a place. A `remote` search that names one runs without it, and `notice` says so. Choosing `anywhere` together with a place is rejected. The assistant should ask before changing the boundary you asked for.

It returns:

| Output | Type | Notes |
| --- | --- | --- |
| `jobs` | list | Up to 20 jobs, with the fields below. Empty when nothing matched. |
| `hasMore` | boolean | Whether there is a next page. A page can hold fewer than 20 jobs and still have one. |
| `cursor` | string or null | Send it back as `cursor` for the next page. |
| `notice` | string, optional | What was searched, how few jobs matched, how many list lower pay or no pay when you gave a figure, or what to try when nothing matched. |

Each job has:

| Field | Type | Notes |
| --- | --- | --- |
| `canonicalId` | integer | The job's ID on LAYIQ, for `get_job_details` and `check_resume`. |
| `title`, `employer`, `location` | strings | As the posting gives them. |
| `compensation` | string or null | The listed pay, such as `$80,000 — $95,000 USD per year`. Pay by the hour, day, week or month is followed by what a full-time year of it comes to, unless the job has fewer hours. `null` means no pay is listed. |
| `workMode` | string | `remote`, `hybrid` or `onsite`. Empty when it is not known. |
| `employmentType` | string | Such as `full_time`, `part_time` or `contract`. Often empty. |
| `postedAt` | string or null | The date LAYIQ has for the posting, in ISO 8601 format. Some are estimates. |
| `url` | string | The job's public page on LAYIQ. |
| `sourceOnly` | boolean | `true` when LAYIQ shows only these fields and the employer's posting has the rest. |

### `search_gaming_jobs`

Searches the game developers, publishers and platforms on LAYIQ's [Gaming Companies](https://www.layiq.co/companies/lists/gaming) list, so it also finds jobs whose titles never mention games. It takes the same filters as `search_jobs`, with an optional `title` in place of `query`. Leave out the title to see every open job at those companies.

It returns the same outputs as `search_jobs`, and these:

| Output | Type | Notes |
| --- | --- | --- |
| `about` | string | Which companies the search covers. |
| `companiesUrl`, `careersUrl` | strings | LAYIQ's list of those companies, and its guide to careers in games. |

### `find_jobs_that_fit`

Answers "What job would be good for me?". It searches recent jobs for the titles given and compares each posting with the work history. The same match, from a resume file, is on LAYIQ's website as [Job Radar](https://www.layiq.co/tools/resume-job-finder).

| Input | Type | Notes |
| --- | --- | --- |
| `workHistory` | list, required | Up to 15 jobs, latest first. Each has a `title` and `duties`, and a `start` and `end` when known. An empty list is an answer too: someone looking for a first job sees open jobs without an estimate. |
| `jobTitles` | list | One to six titles to look for. Without them, the person's own latest titles are searched. |
| `location` | string | A city with its state, a US ZIP code, a whole US state, or `Remote`. Remote jobs are included near a place, unless this also says `not remote`. Leave it out for the whole U.S. |
| `skills`, `education`, `certificates` | lists | Certificates include licenses, with their state and no license number. A job that requires one gets no estimate until it is named. |
| `postedWithinDays`, `excludeJobIds` | string, array of integers | As in `search_jobs`. Without a date, the last 30 days are searched. |

Leave out the name, contact details, health information and ID numbers, and anything about other people. LAYIQ does not store the work history. How it is handled is in the [connector privacy notice](https://www.layiq.co/connectors/privacy).

It returns:

| Output | Type | Notes |
| --- | --- | --- |
| `headline` | string | How good the list is, in a sentence. |
| `jobs` | list | Up to eight jobs, the closest first. Each has the fields of a job in a search, without `employmentType` and `sourceOnly`, and the ones below. |
| `comparedJobs` | integer | How many recent jobs were looked at. |
| `searchedTitles` | list of strings | The titles that were searched. |
| `notice` | string, optional | What to confirm or add, and where this looked. |
| `limits` | string | What the estimate cannot show. |
| `account` | object, optional | Where someone can save these jobs and track their applications, as `text` and `url`. Not needed to open or apply to them. |
| `toolUrl` | string | The same match on LAYIQ's website. |

| Job field | Type | Notes |
| --- | --- | --- |
| `estimatedFit` | number or null | LAYIQ's Estimated Fit, out of 10. An automatic estimate from what was shared, not a prediction of who will be hired. `null` when a license has to be confirmed, when it is below 4.0, or when too little was said to compare. |
| `strongMatch` | boolean | `true` from 7.0. |
| `lowFit` | boolean | `true` when the estimate is below 4.0. The job is there only because of its title. |
| `confirm` | string or null | A license or certification the job requires and nobody mentioned. Ask whether they hold it, then call again with it in `certificates`. |
| `whatMatches` | list of strings | Skills and requirements that are in both the posting and the work history. |
| `checkFirst` | string or null | What the posting asks for and the work history does not show. They may still have it. |

### `get_job_details`

| Input | Type | Notes |
| --- | --- | --- |
| `canonicalId` | integer, required | The job ID returned by `search_jobs` or `search_gaming_jobs`. |

It returns `job`, which has the same fields as a job in a search. These two are added unless `sourceOnly` is `true`:

| Field | Type | Notes |
| --- | --- | --- |
| `description` | string | A short note from LAYIQ, then the posting's text, up to 24,000 characters. The note says that this is LAYIQ's copy and does not show whether the job is still open. |
| `requirements` | list | Parts of the posting. Each has a `kind` (`requirements`, `preferred_requirements` or `responsibilities`) and its `items`. |

### `check_job_posting`

| Input | Type | Notes |
| --- | --- | --- |
| `url` | string | The posting's own link, or a job's LAYIQ link. For many LAYIQ links, the employer's hiring system is asked too. |
| `company` and `title` | strings | Use these when there is no link, or when the link is on a job board such as LinkedIn or Indeed. LAYIQ does not read job boards. It looks for the posting on the employer's own system. |
| `employerId` | string | Only after the tool returned several employers with the same name. |

The result is evidence, never a score or a verdict. It cannot confirm that a recruiter, message or offer is genuine.

It returns:

| Output | Type | Notes |
| --- | --- | --- |
| `outcome` | string | `checked`: one posting was checked. `choose_posting` or `choose_employer`: several fit, so ask which one and call again. `needs_company_and_title`: ask for both. `not_found`: no matching posting could be read, which does not show that a job is fake or closed. |
| `headline`, `detail` | strings | The result in words. |
| `checkedAt` | string | When it was checked, in ISO 8601 format. |
| `evidenceStrength` | object or null | How much LAYIQ could check, as a `label` and a `detail`. |
| `job` | object or null | The posting's `title`, `company` and `location`. Its `url` is the job's LAYIQ page, or `null` when LAYIQ does not list it. |
| `dates` | list | Each date found, with its `kind`, `date` and `source`. |
| `signals` | list | Each thing looked at, with its `title`, `status` and `evidence`. |
| `couldNotCheck`, `notes` | lists of strings | What could not be checked, and what to know about the result. |
| `candidates` | list | With `choose_posting`: each posting's `title`, `location` and `url`. |
| `employers` | list | With `choose_employer`: each employer's `employerId`, `name` and, when known, `openRoles`. |
| `nextStep` | string or null | What to ask or send next. |
| `limits` | string | What the result cannot show. |
| `toolUrl` | string | The same check on LAYIQ's website. |

### `find_related_job_titles`

| Input | Type | Notes |
| --- | --- | --- |
| `title` | string, required | One job title, or a few words about the work. |
| `occupationCode` | string | Only after the tool returned choices to pick from. |

Covers 923 U.S. occupations from the O*NET database. It describes typical jobs, not the person asking, and does not predict who will be hired.

It returns:

| Output | Type | Notes |
| --- | --- | --- |
| `outcome` | string | `found`. `choose_title`: the words fit several kinds of work, so ask which one and call again. `not_found`: no similar title in the data. |
| `headline`, `detail` | strings | The result in words. |
| `startingJob` | object or null | Where the title was placed: `title`, `occupation`, `occupationCode`, `exampleTask`, `preparation` and `otherTitles`. |
| `groups` | list | Closest moves, nearby moves and moves one step further. Each has a `name`, a `meaning` and its `titles`. |
| `choices` | list | Occupations the words could mean: `title`, `occupation`, `occupationCode` and `exampleTask`. |
| `nextStep` | string or null | What to ask or send next. |
| `limits`, `source` | strings | What the result cannot show, and where the data comes from. |
| `toolUrl` | string | The same search on LAYIQ's website. |

Each title in a group has `title`, `occupation`, `occupationCode` and `exampleTask`, and:

| Field | Type | Notes |
| --- | --- | --- |
| `sharedStrengths` | list of strings | Skills, knowledge or software typical of both jobs. Short or empty when O*NET does not rate one of them, and `limits` says so. |
| `mayBeNew` | list of strings | What matters in this job and is not listed for the starting job. Empty when O*NET does not rate the starting job. |
| `preparation` | string or null | How much education, training or experience the job typically takes. |
| `through` | string or null | The job that links the two, for a move one step further. |
| `jobsUrl` | string | Open jobs with this title on LAYIQ. |

### `check_resume`

| Input | Type | Notes |
| --- | --- | --- |
| `resumeText` | string, required | The resume's words with their line breaks. Leave out the name and contact details. They are not needed. |
| `canonicalId` | integer | To compare with a job found on LAYIQ. |
| `jobPosting` | string | To compare with a job from anywhere else: the posting's own text. |

Returns no score and no hiring prediction. It reads words, not a file, so it cannot see columns, tables or text boxes.

It returns:

| Output | Type | Notes |
| --- | --- | --- |
| `headline` | string | The result in a sentence. |
| `findings` | list | What to look at, most important first: `title`, `status`, `detail`, `evidence` and `fix`. |
| `looksFine` | list of strings | Checks with nothing to report. |
| `readAs` | object | How a simple parser reads the text: standard `headings`, `otherHeadings`, and `jobs` with their `title`, `employer` and `dates`. |
| `jobComparison` | object or null | With a job: the `job` (its `title`, `employer` and `url`), a `headline`, and the common skills and tools the posting names, split into `inResume` and `notInResume`. Each has the `term` and whether it was `asked` for as `required`, `preferred` or `mentioned`. Terms in the resume also say `where`. |
| `comparisonNote` | string or null | What the comparison leaves out. |
| `notChecked` | list of strings | What needs the file, such as the layout. |
| `limits` | string | What the result cannot show. |
| `toolUrl` | string | The same check on LAYIQ's website. |

## Results and Errors

Every call finishes in one reply. Nothing runs in the background, so there is no status to check later.

- **It worked:** the result has `ok: true`.
- **Nothing was found:** this is a result, not an error. The list is empty, or `outcome` is `not_found`.
- **It could not be done:** the reply has `isError: true`. `content[0].text` says what happened, in words for the person. A second block, when there is one, tells the assistant what to do. There is no error code and no partial result.

| When | The reply says | What to do |
| --- | --- | --- |
| An input is missing, unknown or out of range | `Input validation error`, with the input's name | Fix that input. |
| The place cannot be located | `LAYIQ could not place that location.` | Use a city with its state, a US ZIP code or a US state. |
| The place is outside the U.S. | `LAYIQ lists U.S. jobs only, and that place is outside the U.S.` | Use a U.S. place, or search remote jobs. |
| `near` or `near_remote` came without a place | `LAYIQ needs a place to search near.` | Ask where the person wants to work. |
| A place came with `anywhere` | `LAYIQ cannot search a place and anywhere at once.` | Keep the place and use `near`, or `near_remote` to add remote jobs. |
| A filter cannot be read, such as pay without a figure | `LAYIQ could not run that search.` | Fix it without widening the search. |
| The cursor is old, or something in it changed | `That page of results has expired.` | Search again without a cursor. |
| The job has closed | `That posting is no longer available.` | Search for another job. |
| The link is not the address of one job posting | `LAYIQ could not use that link.` | Ask for the full address, or for the company and job title. |
| A work history names no job and no duties | `LAYIQ could not read this work history.` | Give each job with its title and what they did there. |
| The resume is too short, too long, or has lost its line breaks | A sentence that says which | Send the whole resume, with each heading, job and bullet on its own line. |
| There are too many calls | `LAYIQ job search is busy. Try again in 12 seconds.` or `in a few seconds`, or the same for another tool. The job checker can say to wait 60 seconds. | Wait as long as the reply says. |
| LAYIQ cannot answer | `LAYIQ job search is temporarily unavailable.`, or the same for another tool | Try again later. |

A tool name the server does not have returns the JSON-RPC error `-32602`. A few requests are refused before they reach a tool:

| HTTP status | Why |
| --- | --- |
| 401 | The request had an `Authorization` header. Leave it out, because there is no sign-in. |
| 403 | The request came from a web page on a site the server does not know. Call it from an app or a server. |
| 405 | The request was not a `POST`. The server opens no event stream. |
| 413 | The request was larger than 128 KB. |
| 503 | The server cannot answer now. Try again later. |

## Limits

Calls are counted each minute on each server instance, across everyone using it. The limits protect the service, so they are not an allowance for one caller, and they can change.

| Tools | Calls a minute |
| --- | --- |
| `search_jobs`, `search_gaming_jobs` and `get_job_details` together | 400 |
| `find_related_job_titles` | 120 |
| `check_resume` | 40 |
| `check_job_posting` | 30, of which 15 by company and title |
| `find_jobs_that_fit` | 15 |

Posting checks and job matches also have a smaller limit for each caller. When four searches or job reads are already running, the next few wait up to 3 seconds for a turn. Posting checks and job matches wait up to 8 seconds. Related titles and resume checks do not wait. When a call is refused, the reply says to wait.

| Size | Limit |
| --- | --- |
| Jobs on a page | 20 |
| `query`, and `title` in `search_gaming_jobs` | 1,024 characters |
| `resumeText` | 20,000 characters and 700 lines |
| `jobPosting` | 20,000 characters |
| One request | 128 KB |

## What It Does Not Do

- It does not open a LAYIQ profile, saved resume, saved jobs, application history, account email or billing.
- It does not run a Fit Analysis or show the Fit in your LAYIQ account. `find_jobs_that_fit` estimates from what you share in the chat.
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

Open [LAYIQ in ChatGPT's plugin directory](https://chatgpt.com/plugins?search=LAYIQ), select **Job Search by LAYIQ**, then **Install plugin**. That is LAYIQ Jobs under its name in ChatGPT. ChatGPT uses an installed plugin when it fits your request. To be sure it uses this one, type **@** and choose Job Search by LAYIQ.

Step-by-step guide: <https://www.layiq.co/connectors/chatgpt>

### Claude

Add it from [Claude's connector directory](https://claude.ai/directory/layiq-jobs). In a shared workspace, an owner may need to add it first.

Step-by-step guide: <https://www.layiq.co/connectors/claude>

### Muse

Send Meta's Muse this message:

```text
Create a custom connector to LAYIQ Jobs, a public job search service. It is a hosted MCP server over Streamable HTTP at https://www.layiq.co/mcp?utm_source=muse&utm_medium=connector and it needs no sign-in or API key. Connect to it, test a job search, and save it as a skill so you use it whenever I ask about jobs, a job posting or my résumé.
```

Muse asks to share information with layiq.co. **Allow once** covers one request, and setup makes several. **Always allow this site** covers them all. Meta does not review custom connectors.

Step-by-step guide: <https://www.layiq.co/connectors/muse>

### Grok

In Grok Bot, open [LAYIQ Jobs in Grok's plugin marketplace](https://grok.com/marketplace/plugins/layiq/layiq-jobs) and choose **Add to Grok Bot**.

On grok.com, open [Connect Apps](https://grok.com/connectors), scroll to the end of the list and choose **Add a custom connector**. Enter `LAYIQ Jobs` as the name and `https://www.layiq.co/mcp` as the server URL, leave the headers empty, then choose **Add MCP**.

Step-by-step guide: <https://www.layiq.co/connectors/grok>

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

On December 22, 2026, Cursor's command-line tool connected to this server and listed the six tools of that day. LAYIQ has not yet tested a full chat in Cursor.

### Any Other MCP Client

Point a client that supports remote MCP servers over Streamable HTTP at the plain address. No API key, OAuth credentials or request headers are required. Copy this `mcpServers` entry. The `.mcp.json` file in this repository is the same entry with the `grok` label, because the plugin marketplace can read it:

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
| `.cursor-plugin/plugin.json` | The same plugin in the Cursor format, with the logo. |
| `mcp.json` and `.mcp.json` | Connect it to the server above. Their address carries the `grok` label, because this package is for Grok's plugin marketplace, which also serves Cursor. |
| `skills/find-jobs/SKILL.md` | Tells an assistant which tool fits which question, and how to report what comes back. |
| `skills/get-started/SKILL.md` | Suggests what to ask first. |

## Links

- Setup guides for every assistant: <https://www.layiq.co/connectors>
- Connector privacy notice: <https://www.layiq.co/connectors/privacy>
- Privacy policy: <https://www.layiq.co/privacy>
- Support and contact: <https://www.layiq.co/support>

What you type into a search or share for a check is sent to LAYIQ, and can contain personal information if you include it. The privacy notice above describes how it is handled.

## Trademarks

ChatGPT, Claude, Muse, Grok, Cursor and other product names are trademarks of their respective owners. Naming a client here describes how to configure it and does not imply any partnership with or endorsement by its owner.

## License

See the [LICENSE](LICENSE) file. It covers the documentation and configuration in this repository only, not the LAYIQ website or service.
