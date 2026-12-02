# Job Radar

Job Radar is a set of n8n workflows that finds remote jobs, scores each one against my profile with AI, and prepares a tailored one page resume for the good ones. It logs every job to Google Sheets and posts the best three to Slack. These workflows never send an application.

**Narrated demo video (3 minutes):** https://www.loom.com/share/d424d5daa8e54764af53b2a847fac8c3

## How the workflows connect

```mermaid
flowchart TD
    A[Himalayas, Remotive, SerpApi] ==> B[Job Radar]
    B ==> C[Jobs tab in Google Sheets]
    B ==> D[Top 3 to Slack]
    B ==> E[Radar Intake]
    E ==> F[(Radar Queue sheet)]
    F ==> G[Radar Triage]
    G ==> F
    F ==> H[Radar Tailor, not in this repo]
    H ==> I[Radar Tailor core]
    I ==> H
    H ==> F
    F ==> J[Radar Resume PDF]
    J ==> K[PDF in Google Drive]
    J ==> F
```

1. **Job Radar** (`workflows/job_radar.json`) runs once a day. It pulls jobs from three sources, removes repeats, scores them with Gemini in batches of 10 and hands every scored role that is open to Vietnam, or unclear about it, to intake.
2. **Radar Intake** (`workflows/radar_intake.json`) gives each role an id from its posting link, skips duplicates and recently contacted companies, finds out how to apply, and adds the role to the queue.
3. **Radar Triage** (`workflows/radar_triage.json`) runs daily. It lowers the score of older postings, drops weak ones, and decides which roles I apply to by hand and which go to tailoring.
4. **Radar Tailor core** (`workflows/radar_tailor_core.json`) tailors one posting. The model may only pick lines from a fact bank, and code checks every claim before a package passes. The fact bank in this repo is a short made up sample. A small workflow called Radar Tailor, not in this repo, feeds it roles from the queue.
5. **Radar Resume PDF** (`workflows/radar_resume_pdf.json`) renders the resume to PDF, keeps the fullest version that fits one page, saves it to Google Drive and writes the link to the queue.

## Stack

* n8n, self hosted
* Gemini for scoring and tailoring, with a backup model for scoring
* Google Sheets for the job log, the queue, the settings and the error log
* Slack for the daily top three and for alerts
* SerpApi (Google Jobs), plus the Himalayas and Remotive job APIs
* Also used: a local Qwen model through Ollama to read unclear postings, Gotenberg in Docker to print PDFs, and Google Drive to store them

## How errors and rate limits are handled

* Calls to outside services retry up to 3 times with a 5 second wait, except the Gemini scoring step (2 tries) and the Gemini tailoring step (described below). Most failed steps then go to an error branch that writes the step, the message and a link to the run to an Errors tab. If that write fails too, Slack is told.
* If one job source fails, the other two carry on.
* Scoring sends 10 jobs per request with a 7 second pause between batches. If the main Gemini model fails, the same batch goes to the backup model.
* If both models are rate limited, the batch waits 60 seconds and tries again, up to 3 times. After that, or on any other error, its jobs are saved as Needs review. They are not marked as seen, so a later run that finds them again scores them again.
* Every score is matched back to its job by id, and a job the model skipped is saved as Needs review.
* In the tailoring core each attempt makes exactly one Gemini request, so usage can be counted. A quota error stops that job at once with no retry. Other failed calls, and answers that fail the checks, get one more attempt by default after 5 seconds, then the role is handed to a person.
* PDF rendering stops Gotenberg at the end, and also after a failure in the render steps.

Two real runs shaped this. In the first, 61 of 79 jobs hit the rate limit, and all 61 were logged and kept. In a later run the main model was overloaded on every call, and the backup model scored all 95 jobs.

## Before you import

The workflow files have no credentials in them. Select your own credentials on each node, then replace these placeholders:

* `YOUR_SHEET_ID`: the spreadsheet with the Jobs and Errors tabs
* `YOUR_RADAR_QUEUE_SHEET_ID`: the spreadsheet with the Queue, Config and Log tabs
* `YOUR_DATA_TABLE_ID`: the n8n data table of jobs already seen
* `YOUR_RADAR_INTAKE_WORKFLOW_ID`: the id of Radar Intake after you import it
* `YOUR_ERROR_WORKFLOW_ID`: your own error workflow
* `you@example.com`: your email address, and `Your Name` and the sample links in the resume template
* The fact bank in Radar Tailor core and the sample resume in Radar Resume PDF are made up. Replace them with your own true facts.

The PDF step also needs a small local service that starts and stops Gotenberg and serves the fonts. That service is not in this repo.
