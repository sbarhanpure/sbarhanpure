<p>
  <a href="https://sbarhanpure.com">
    <picture>
      <source media="(max-width: 640px)" srcset="./assets/ozarks-cover-mobile.webp">
      <img src="./assets/ozarks-cover.webp" width="100%" alt="Sandeep Barhanpure, co-founder and CTO of Terrain AI Labs in Bentonville, Arkansas. An illustrated cyclist rides an Ozarks trail.">
    </picture>
  </a>
</p>

**I run engineering organizations. I still write code.** At Walmart, my team cut the time to launch a benefits program from six months to four weeks.

**How I work.** I look for problems that fall between teams. Before I write a spec, I write down who's stuck and what should get easier. Then I build the smallest version they can try.

**How I apply AI.** In Member360, code finds the relevant plan section and AI explains it. I give the model a specific job, test its answers against known examples and leave the final call with a person.

## What I've built

| Project | What it's for |
| --- | --- |
| [Traverse](https://www.terrainailabs.com/traverse) | A coding agent says it's done. Traverse puts the code changes, test results and open review questions on one screen so you can decide whether to merge. |
| [Niko](https://askniko.ai) | Tell Niko what you'd like to change about your wellbeing. It helps you find a benefit your employer already offers and choose one step that fits your week. [Try a sample plan](https://www.terrainailabs.com/products/ask-niko). |
| Craftaway | B Home Management can compare a provider's nightly rate with its own, down to the cent. The Rust app also checks bookings and turnovers against our PostgreSQL records. The Mac app tracks owners. |
| Cove TV | I built a player for my own streams on a Sony Android TV. The same Media3 player handles live previews and fullscreen playback. Movies resume where I left off. |
| Cove Launcher | Put the six apps you actually watch on the first screen. Rearrange them with the TV remote and open everything else from the full app grid. |

<details>
  <summary><strong>6 more builds in health, property and publishing</strong></summary>

| Project | What it does |
| --- | --- |
| [Member360](https://member360.ai) | See why a sample claim was denied and read the plan section behind the explanation. An unknown code stops the [Python lookup](https://github.com/sbarhanpure/member-360-agentic-experience-layer/blob/55b486814fd4601610ca3dad314c6e44e38ddb75/backend/app/services/reconciliation.py#L29). [Try it offline with synthetic data](https://github.com/sbarhanpure/member-360-agentic-experience-layer). |
| [Cadence AI](https://www.terrainailabs.com/products/cadence-ai) | A guest checks in this afternoon. Has the cleaner confirmed? Cadence brings B Home the booking times and the cleaner's last update. [Walk through a same-day turnover](https://www.terrainailabs.com/work/b-home-management). |
| B Home Ops | Give a recurring property task a schedule and follow it through to the result. A Slack relay sends work to a cloud worker, and one dashboard shows how it went. |
| Pith | See the exact wording each brand approved and do a dry run before posting. Pith stores drafts in SQLite and asks for fresh approval if I change even one sentence. |
| [RadioTour](https://sbarhanpure.com/projects/radiotour) | I can keep rough drafts beside finished stories. RadioTour checks each post's status and builds only the published ones into Team Terrain's journal. |
| RadioTour cross-posting | Before a worker distributes a post, it reserves the cost in a shared ledger. I can see how much of the publishing budget I've already committed. |

</details>

<details>
  <summary><strong>15 engineering tools and experiments</strong></summary>

| Project | What I used it for |
| --- | --- |
| [Monty](https://sbarhanpure.com/projects/monty) | Which open pull requests might land by Friday? Monty runs 1,000 simulations and saves the forecast so I can compare it with what actually merged. |
| [Zeki](https://sbarhanpure.com/projects/zeki) | Ask why the team made a decision. Zeki searches a local graph and wiki, then points a new coding agent to the file and line where we recorded it. |
| [Harness](https://sbarhanpure.com/projects/harness) | Limit a coding agent to the files its task needs. Every approval names the exact commit, so a later edit goes back for review. |
| Team Terrain Hub | A fresh agent session can look up what the last one decided. Its handoff, engineering notes and the team's working rules are searchable in one place. |
| [GitHub governance and CI policy checker](https://sbarhanpure.com/projects/ci-policy) | Even a change to the review rules has to pass review. A separate, pinned copy of the checker runs the rules the team already approved. |
| [Jev integration](https://sbarhanpure.com/projects/jev) | Give a reviewer a second opinion on risky code. Jev can flag a change for a closer look. The human reviewer's risk rating sets the minimum. |
| [Dependency graph audit](https://sbarhanpure.com/projects/graph-engineering) | A task can look finished while something it depends on is still missing. I traced Graphify's results back to the source to find missing dependencies and stale graphs. |
| [Changed-test check](https://sbarhanpure.com/notes/evaluation) | Did the test you edited actually run? This check runs the new test before an older, passing copy can replace it. |
| [Agent handoff check](https://sbarhanpure.com/notes/handoff) | An agent session can have the right name and the wrong process. This check verifies who's listening before the next task goes through. |
| [Token-cost pilot](https://sbarhanpure.com/projects/token-cost-pilot) | A script waited for CI on five documentation changes. Median lead-agent use was 16.2M tokens versus 31.3M on five comparison runs. Every pilot run still needed help. |
| Niko activity and recovery sync | Niko can put a hard ride in context with Strava workouts and recovery data from Oura or WHOOP. If an import stops halfway through, it resumes where it left off. |
| Niko runtime and evaluations | I can check a prompt change against 50 questions about known data and compare models on the same ten issue-writing tasks. Niko's TypeScript runtime also cancels stalled replies. |
| Niko ops dashboard | If Niko usage drops, I can check when that number last updated before deciding whether to investigate the app or refresh the report. |
| Terrain Advisor Channel | I can ask our engineering advisor a question from Slack, where the team works. Railway runs the advisor, its scheduler and its budget service. |
| GitHub Actions trials | When two versions of a CI rule exist, which one actually ran? My trial shows which copy GitHub uses on a pull request and which it uses in the merge queue. |

</details>

<details>
  <summary><strong>7 personal tools and workflows</strong></summary>

| Project | What it does |
| --- | --- |
| Claude Usage Tracker | Find the repo using the most Claude tokens. My Mac reads raw Claude Code usage, estimates cost by project and alerts me as I approach my budget. |
| Productivity Tracker | When work slows down, I can check review times, failing builds, model usage and machine load across my repos from one terminal. |
| GitHub Traffic Tracker | Months after a traffic spike, I can still see where visitors came from and how many clones the repo got. A daily snapshot keeps that history. |
| Sweet Nothings | I wanted a small way to stay in touch. My Mac writes an original note and sends it through iMessage on a schedule I set. |
| Sandeep Brand Ops | On Friday I can put a LinkedIn post's results next to the exact words I approved. That gives me something specific to try in the next draft. |
| [Engineering skills](https://github.com/sbarhanpure/anthropic-skills) | Take my pull-request review, product brief and test-first checklists into your next repo. Each skill is a Markdown file you can read and change. |
| AI Principles | When a prompt starts giving worse answers or a model spends too much, I have a place to start. I wrote down the failure, the rule and how to test it. |

</details>

<details>
  <summary><strong>5 sites and prototypes</strong></summary>

| Project | What I made |
| --- | --- |
| [Terrain AI Labs](https://www.terrainailabs.com) | Walk through a coding agent's review or a same-day rental turnover. I built the lab site and its clickable design draft to show where people make decisions with the software. |
| [My engineering portfolio](https://sbarhanpure.com) | Open a case study and check my work for yourself. You'll find diagrams, sample runs and results, including a forecast where a simple lookup did about as well as the model. |
| Sunnyside Earthworks | See what a clearing or grading job could change on a property. This site concept has four before-and-after comparisons you can explore by touch or keyboard. |
| Terrain Milestones | When someone asks what shipped, I can open the evidence beside the milestone. I built this private site so the team can check each delivery claim. |
| Niko product previews | I can walk someone through Niko before handing them the app. A clickable founder presentation and web previews show the product idea, launch artwork and teaser. |

</details>

## Inside Traverse

In the sample review, 213 tests passed. The reviewer still had a question about how the app saved settings.

<p>
  <a href="https://www.terrainailabs.com/traverse">
    <picture>
      <source media="(max-width: 640px)" srcset="./assets/traverse-review-mobile.png">
      <img src="./assets/traverse-review.png" width="100%" alt="In the public Traverse demo, 213 tests pass. A reviewer flags how settings are saved and asks whether to fix it in this change.">
    </picture>
  </a>
</p>

[Open the sample review](https://www.terrainailabs.com/traverse). For our own agent team, I tied each approval to the exact Git commit. If the builder pushed a fix after review, it needed a fresh approval. [See the review checks](https://sbarhanpure.com/projects/harness).

## Inside Monty and Zeki

**Monty** runs 1,000 simulations to forecast when a pull request will merge. I used Kaplan-Meier survival curves so still-open requests count. Across 183 pull requests, a simple historical lookup did about as well. [See the forecast and its baseline](https://sbarhanpure.com/projects/monty).

A new coding agent can ask **Zeki** about an old decision. In this sample outage, Zeki found the exact line in the wiki without calling a model. [See the full sample run](https://sbarhanpure.com/projects/zeki).

```text
$ zeki query "login outage" --budget 600
...
wiki/incident/login-outage.md:1:# Incident: login outage (40 minutes)
```

## The token experiment

We modeled the workflow in TLA+. The TLC model checker found two cases where the agent woke up needlessly. In one, there was no work ready. In the other, it only needed to read a test result. The revised model met all four rules.

We then let a script wait for checks on five documentation pull requests and compared them with five that used our usual workflow.

<p>
  <a href="https://sbarhanpure.com/projects/token-cost-pilot">
    <picture>
      <source media="(max-width: 640px)" srcset="./assets/token-pilot-mobile.png">
      <img src="./assets/token-pilot.png" width="100%" alt="Median tokens per pull request for the lead agent. Usual workflow, 31.3 million. With the script, 16.2 million.">
    </picture>
  </a>
</p>

The agent still had to step back in on all five pilot runs. [Read the experiment](https://sbarhanpure.com/projects/token-cost-pilot).

<details>
  <summary><strong>Teams I've led</strong></summary>

- At Walmart, I lead engineering work in Health & Benefits. My team built the self-service tool for launching benefits programs.
- At AWS, I led 50 people across contracts and customer analytics. We combined five contract systems and cut overhead by 80%.
- At MTM Health, I started as the first data hire and grew a team of 30. Our dispatch system helped cut missed trips from 9% to 3%.
- At RBL Bank, I worked on pricing, reporting and risk.

At least 25 people I've managed now lead organizations of their own.

</details>

[Portfolio](https://sbarhanpure.com) · [Terrain AI Labs](https://www.terrainailabs.com) · [LinkedIn](https://www.linkedin.com/in/sandeepbarhanpure) · [Email](mailto:sandeep@terrainailabs.com)
