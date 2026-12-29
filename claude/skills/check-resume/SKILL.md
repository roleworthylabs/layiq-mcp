---
name: check-resume
description: Check a resume's wording with LAYIQ Jobs. Use when someone shares their resume and asks to check it for applicant tracking systems (ATS), or to compare its wording with a job posting.
license: MIT
---

# Check a Resume

1. Use only the resume the person shares for this check. If they have not shared one, ask. Do not look through their other files, memory or past chats for one.
2. Before calling `check_resume`, leave out the name, contact details, links, birth date, ID numbers, health information and other people's names, and keep the line breaks.
3. To compare with a job, add the `canonicalId` of a job from a LAYIQ search, or the posting's own text.
4. Report the findings and the terms the posting names that the resume does not. Do not add a skill or experience the person has not confirmed.
5. The check gives no score and does not predict who will be hired. It reads words, not layout: the LAYIQ link in the result opens a free checker that reads the file in the browser.
