# LAYIQ Jobs

Job search for the U.S., from your chat: find open jobs, see which ones fit your work history, check whether a posting is still listed, find related job titles and check your resume's wording. Read-only, with no account or sign-in. It does not apply for you.

## What You Can Ask

- "What job would be good for me?" with your resume or a few lines about your work
- "Find remote customer service jobs, ideally $50,000 or more."
- "Find data analyst jobs within 25 miles of Chicago, Illinois."
- "Is this job still open?" with a link to the posting, its LAYIQ link, or the company and job title
- "I'm a data analyst. What other job titles are connected to mine?"
- "Check my resume for ATS problems, then compare it with this job."
- "Find producer jobs at video game companies, remote or near Los Angeles."

## What Is in the Plugin

Four skills (find jobs, find jobs that fit, check a job posting, check a resume) and one hosted server, https://www.layiq.co/mcp, with seven read-only tools. The plugin runs no code on your computer and installs nothing else.

## What Is Sent

What Claude passes to a tool is sent to that server:

- For a search: your search words, filters, place and pay preference, and the IDs of jobs to leave out
- For one job: its ID or link, or the company and title
- For related titles: a job title or a few words about the work
- Only when you ask for jobs that fit: your jobs with their dates and duties, skills, education, licenses, the job titles to look for and where you want to work
- Only when you ask for a resume check: your resume text, and the job or posting to compare it with

LAYIQ does not store your work history, your resume text or a posting you paste. To check a posting, the server may read the employer's public job page or hiring system. Details are in the [connector privacy notice](https://www.layiq.co/connectors/privacy).

## How to Read the Answers

- Lists U.S. jobs only.
- Missing pay means unknown. A pay preference does not remove jobs with lower or unlisted pay.
- A remote job can still be limited to certain states or countries.
- A posting check is evidence, not a verdict.
- Estimated Fit is automatic and comes only from what you share. It is for your own job search and does not predict who will be hired. Some jobs show none: a license or certification has to be confirmed, the fit is weak, or too little could be compared.
- A resume check is not a score or a hiring prediction.

## If Something Does Not Work

- Claude did not use LAYIQ: check that the LAYIQ Jobs connector is added and turned on, then ask again and name LAYIQ.
- "LAYIQ job search is busy": wait as long as the message says, then try again.
- No jobs found: change one thing at a time, such as the distance or the title.

Help: https://www.layiq.co/support or support@layiq.co. Terms: https://www.layiq.co/terms. Provided by Roleworthy Labs Inc.
