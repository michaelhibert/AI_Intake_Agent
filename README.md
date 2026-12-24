# AI Use-Case Intake Agent

A Python notebook that uses the Claude API's tool use to review AI use-case requests for an executive oversight committee (EOC). Before recommending a decision, the agent checks an existing project portfolio for overlap, using tools it decides when to call.

Builds on my [AI Use-Case Intake Summarizer](https://github.com/michaelhibert/ai-intake-summarizer).

## The problem

New AI requests often overlap work already in progress, paused or in pilot elsewhere. A reviewer who only reads the request can't see that. A good intake review checks the portfolio first, then recommends a decision.

## How it works

1. **Portfolio:** a small list of existing projects, each with a name, department and status.
2. **Two tools,** written as plain Python functions and described to Claude:
   - `search_portfolio(keyword)`: finds projects whose name contains a keyword.
   - `list_department_projects(department)`: lists every project in a department, whatever it's named.
3. **Agent loop (`run_agent`):** sends the request, runs any tools Claude asks for, sends the results back, and repeats until Claude finishes, with a limit of 5 rounds.
4. **System prompt:** Claude acts as a portfolio manager for the EOC. It must check the portfolio first, then answer with Summary, Overlap, Risks and Recommendation (Proceed, Pilot, Needs more information, Decline, or Merge with existing project). It must say what the tools couldn't show and never invent details.

The notebook also includes one round done by hand, step by step, to show what happens inside the loop.

## Results

| Submission | Tools used | Overlap found | Recommendation |
| --- | --- | --- | --- |
| Finance: flag duplicate vendor invoices | [fill in] | Invoice Automation (RPA), in progress | [fill in] |
| Marketing: "use AI for stuff" | [fill in] | [fill in] | [fill in] |
| HR: rank candidates, auto-reject the bottom half | list_department_projects, search_portfolio | Resume Screening Pilot, paused | Decline |

## What broke, and what fixed it

**The HR request: a missed overlap.** The portfolio already held a paused "Resume Screening Pilot" in HR.

| Run | Change | Overlap found? |
| --- | --- | --- |
| 1 | Original wording; name search only | No: the review said "None found" |
| 2 | Wording rewritten to mention the earlier pilot | Yes, but only in round 2, by trying new keywords |
| 3 | Original wording; department tool added | Yes, in round 1, from the portfolio alone |

- **Ambiguous input.** "Currently paused for pilot review" was read as a request awaiting review, not a pilot that had run and been paused.
- **Tool too narrow.** The name search couldn't match "HR," "candidate" or "hiring" to "Resume Screening Pilot." Claude asked the right question; the tool couldn't answer it.
- **Fix:** a department tool that finds related projects regardless of their names or the request's wording.

**Other findings:**
- Run-to-run variation: the same request produced different searches and sometimes different recommendations.
- A repeated small invention: one summary said the model was "trained on" invoice data the request only said existed.
- Adding a second tool broke code written for one tool, until every place that runs tools checked the tool's name.

**Lesson:** good outcomes need clear inputs, capable tools, and an agent that flags what it can't tell. Any one of those alone falls short.

## Limitations and next steps

- Tested on three sample requests and a three-project portfolio. A real deployment would need a larger test set and a way to measure review quality across many runs.
- Exact-match department search depends on consistent department names.
- No error handling yet for unexpected tool requests or API failures.
- Next: load the portfolio from a CSV, add structured JSON output for logging, and evaluate the agent's decisions across many runs.

## Setup

- Built in Google Colab with the `anthropic` library, using the `claude-haiku-5-5` model.
- The API key is stored in Colab Secrets as `ANTHROPIC_API_KEY` and is never written in the notebook.
