# Job search assistant: setup guide

This guide sets up a Claude assistant that finds job offers, applies to them, and tracks the replies for you. It works for alternance, CDI and internships. Setup takes about 30 minutes, then the assistant runs largely on its own.

## What you get

- A search of recent offers (last 2 weeks by default), filtered to your level and skills.
- One CV per offer, tailored from your real CV without inventing anything.
- Applications sent for you, with every one logged in a tracker, including which CV was sent.
- A daily email check at a time you choose: rejections, closed offers and interviews are updated in the tracker, and you get a short summary.

## What you need

1. **A Claude account** with projects, the built-in browser (Claude desktop app) and the job-search-assistant skill added.
2. **A dedicated email address** used only for applications (for example a new Gmail account). Connect it to Claude with the Gmail connector so it can read replies. Claude never sends email from it without your OK.
3. **Your CV** as a PDF, plus its source file (Word or LaTeX) if you have one.
4. **The two templates:** `profil_candidat_TEMPLATE.xlsx` (your profile) and `suivi_candidatures_TEMPLATE.xlsx` (the tracker).
5. **Accounts** on the job sites you want (LinkedIn, HelloWork, JobTeaser, Welcome to the Jungle, APEC...), created with your applications email.

## Getting started: the first session

1. **You give Claude your CV.** A PDF is enough; add the Word or LaTeX file if you have one.
2. **Claude asks what you're looking for:** the type of job and contract, the country, and the cities in order of preference. It also asks your start date, plus your school and rhythm for an alternance.
3. **Claude analyses your CV and builds your profile:** your experience and total years, each tool with how long you've used it, your level, languages and degrees, and the usual tools for the role that you don't have yet. It fills in the profile sheet and pre-fills every common question the CV already answers, then shows you a short summary to correct.
4. **You answer the remaining common questions** in one sitting: work permit, salary, mobility, consents and so on. Claude doesn't apply anywhere before this is done. If a form later asks something new, Claude skips that offer for now, adds the question to the sheet and asks you in its next summary.
5. **Claude asks for the access and accounts it needs**, all in one message:
   - an email address for applications, connected with the Gmail connector;
   - you sign in to each job site for your country in Claude's browser (you type the passwords);
   - access to a folder for your CV files;
   - your CV uploaded once to each site;
   - the time for the daily check.
6. **Let the fun begin:** Claude searches, filters, adapts the CV, applies, logs everything and checks replies every day.

## Market overview: most requested tools and experience

For every offer it reads, including the ones it skips, Claude writes in the tracker which tools the offer asks for, how many years of experience it wants, and which of those tools are missing from your CV.

The **"Tendances"** tab then counts it all automatically:

- how many offers ask for each tool (Python, SQL, Spark, AWS, dbt, Airflow and so on), as a number and a percentage;
- whether each tool is on your CV;
- a "work on this first" flag for tools asked for by 3 or more offers that you don't have yet;
- how many offers ask for 0-1, 2, 3-4 or 5+ years, and the average.

Claude also names the top 5 tools and your main gaps in its summaries, so you know which skill to learn next and which true keywords to put forward on your CV.

## Small CV changes for each offer

For every application, Claude makes a copy of your original CV with a few small changes for that offer. At a glance the CV looks the same, and nothing on it is invented.

| Claude may | Claude never |
| --- | --- |
| Use the offer's job title under your name, if it is true | Add a tool, task, result or certificate you don't have |
| Reword the summary line with the offer's keywords | Change dates, companies, job titles held, degrees or numbers |
| Move the tools the offer asks for to the front of the skills list | Change the layout, fonts, page count or photo |
| Put the most relevant experience bullets and projects first | Start from an adapted copy instead of the original |

Each file is named after the company. The tracker records which file was sent and what changed, for example "title → Data Engineer; Spark, AWS first". You review the first two or three, and once you approve the style Claude carries on by itself.

## How it works day to day

| Step | What Claude does | What you do |
| --- | --- | --- |
| Search | Finds offers that are still live and recent | Nothing |
| Filter | Drops offers that need too many years, a missing language or a key tool you lack | Say if a rule is too strict |
| Duplicates | Checks the tracker before every application | Nothing |
| CV | Tailors your CV, keeping page count, layout and photo | OK the first versions |
| Apply | Fills forms, unticks optional boxes, submits | Sign-ins, CAPTCHAs, file pickers, OK on motivation texts |
| Log | Adds the row to the tracker with the CV file name | Add rows for applications you send yourself |
| Follow-up | Reads replies and updates statuses | Answer recruiters yourself |

## Rules the assistant always follows

- **True only.** Nothing is invented. Years of experience come from your CV, and 0 for tools that aren't on it.
- **Your CV stays yours.** Same layout, same number of pages, photo untouched.
- **No sending on your behalf.** No email, message or reply goes out without your OK.
- **No passwords, CAPTCHAs, ID or bank numbers.** You handle those.
- **Optional consents stay off.** No newsletters, talent pools or "follow company".
- **Blocked means skipped.** If a form is stuck, the offer is marked "Ignorée (bloquée)" with the reason, and the search moves on.

## Tips from real use

- Offers older than 2 to 3 weeks are often already filled. Stick to recent ones.
- LinkedIn Easy Apply is the fastest channel. Many "apply on company site" links open popups that need your click.
- LinkedIn sends replies to your LinkedIn email. Use the applications email there too, or check both inboxes.
- For alternance, the rhythm (for example 1 week school / 2 weeks company) and the start date are the most common reasons for a mismatch. Put them in the profile.
- Check the tracker's "Écartées" sheet now and then. It shows why offers were dropped, which helps you adjust the filters.
