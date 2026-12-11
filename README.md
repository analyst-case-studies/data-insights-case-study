# Sr. Analyst, Data Insights: Case Study

Thank you for making it to this stage. This case is your chance to show how you work when the question is yours to choose.

## The situation

You have just joined the analytics team of a pharmaceutical distributor with four distribution centers (DCs). The company and all data in this repository are fictional.

The VP of Distribution Operations has given you 30 minutes on her calendar next week. She has asked you one thing:

> "Look at our data from the last six months and bring me one thing I should act on. Show me the evidence, tell me what it is worth, and tell me what you would do."

You choose the question. There is no single right answer, and several findings in this data are worth her time. We care more about how you choose, check and explain your finding than about which one you pick.

## What you have

The `data/` folder holds eight CSV files covering June 1 to November 29, 2026:

| File | What it holds |
| --- | --- |
| `order_line.csv` | Customer order lines for a sample of accounts |
| `shipment.csv` | Shipments against those order lines, with carrier, delivery time and freight cost |
| `labor_daily.csv` | Daily labor hours and lines picked for each DC and shift |
| `inventory_weekly.csv` | Units on hand for each DC and item, every Monday |
| `item.csv`, `customer.csv`, `carrier.csv`, `dc.csv` | Reference tables |

`data/DATA_DICTIONARY.md` describes every column. Treat the data as you would real operational data: it has not been cleaned for you.

**Assumptions you may use.** These come from Finance:

- Labor costs $32 per regular hour and $48 per overtime hour, fully loaded.
- The accounts in `order_line.csv` represent about 5% of the network's sales dollars.
- The company's gross margin is the difference between `unit_price` and `unit_cost` in `item.csv`.

If you need any other assumption, make it, state it and explain why it is reasonable.

## What to deliver

Work in your own repository (see "How to submit" below) and commit as you go. We read the commit history.

1. **`EXECUTIVE_SUMMARY.md`** (or a one-page PDF): one page for the VP. Lead with your answer. Include the evidence, the value as a range, your recommendation, who should own the action, and how you would measure whether the benefit was real. Include at least one chart designed for her. If you use Markdown, commit the chart as an image file in the repository and link to it so it displays on GitHub.
2. **Your analysis**, in the repository. Use any tools you like: Python, R, SQL, Excel, Power BI, Tableau or others. Whatever you use must be documented in the repository so a reviewer can follow and reproduce it:
   - Code and queries: commit the files, with steps to run them.
   - Files from GUI tools, such as `.pbix`, `.xlsx` or `.twbx`: commit the files, plus written steps and screenshots of the key views.
3. **`METHODS.md`**: how you got there. Cover:
   - the checks you ran on the data and any problems you found, with how you handled each
   - your assumptions and the main limitations
   - what else you looked at and why you set it aside
   - what you would do next, and any data you would ask for
4. **`AI_USE.md`**: which AI tools you used, if any, what you used them for, and how you checked the output. Using AI is allowed. Not disclosing it is not.
5. **A `README.md` in your repository** that explains how it is organized and how to reproduce your work from start to finish.

`SUBMISSION_TEMPLATE.md` has a starting outline for each file.

**Time.** Plan on about 4 hours of work. Please do not spend much more; we are not grading polish. You have 5 calendar days from when you receive this link. Your invitation gives the exact deadline.

## How to submit

You need a GitHub account. If you do not have one, create a free account at github.com. Working in GitHub is part of this exercise.

1. On this repository's page, click **Use this template**, then **Create a new repository**.
2. Make your new repository **Private**. Do not fork this repository, and do not open issues or pull requests here, because other candidates can see them.
3. Do your work in your repository and commit as you go.
4. In your repository, go to **Settings > Collaborators** and invite the GitHub username your recruiter gives you.
5. Reply to your recruiter with the link to your repository by the deadline in your invitation.

Please keep your repository private after the process ends, and do not publish your solution elsewhere, so the case stays fair for future candidates.

## What happens next

We will read your repository before a 20-minute review in which you walk us through your finding. Be ready to explain your choices and answer questions about any part of the work.

## Questions

If something is unclear, make a reasonable assumption, write it down in `METHODS.md` and keep going. For logistics questions, contact your recruiter.
