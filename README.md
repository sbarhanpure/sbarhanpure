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

## What I built this year

December 18, 2025 to December 18, 2026. I built the two TV apps for my own living room.

| Project | What I built |
| --- | --- |
| [Traverse](https://www.terrainailabs.com/traverse) | I use this desktop app to see what a coding agent changed, which tests ran and what still needs a decision before I merge. |
| Craftaway | The Mac app tracks property owners for B Home Management. The hosted Rust app checks bookings, turnovers and nightly rates against our own records in PostgreSQL. |
| Cove TV | One Media3 player handles live previews and fullscreen playback on my Sony Android TV. Movies resume where I stopped. |
| Cove Launcher | I can rearrange my six favorite apps with the remote and open the rest from the same home screen. |

<details>
  <summary><strong>7 more builds in health, property and publishing</strong></summary>

| Project | What it does |
| --- | --- |
| [Niko](https://askniko.ai) | Niko started as an endurance coach. Now it helps employees find their benefits and pick a wellbeing goal for the week. [Try a sample plan](https://www.terrainailabs.com/products/ask-niko). |
| [Member360](https://member360.ai) | It helps people understand a denied claim. An unknown denial code stops the [Python pipeline](https://github.com/sbarhanpure/member-360-agentic-experience-layer/blob/55b486814fd4601610ca3dad314c6e44e38ddb75/backend/app/services/reconciliation.py#L29) before it offers an explanation. [Run a sample claim offline](https://github.com/sbarhanpure/member-360-agentic-experience-layer). |
| [Cadence AI](https://www.terrainailabs.com/products/cadence-ai) | B Home uses Cadence to plan the day's property work. I built a React demo of a [same-day turnover](https://www.terrainailabs.com/work/b-home-management). |
| B Home Ops | A scheduler and a Slack relay send property jobs to a cloud worker. I can check the results in one dashboard. |
| Pith | I keep each brand's drafts in SQLite and can do a dry run before posting. If I edit an approved post, I have to approve it again. |
| [RadioTour](https://sbarhanpure.com/projects/radiotour) | My static site generator builds Team Terrain's journal and skips unpublished drafts. |
| RadioTour cross-posting | It reserves the cost of a post before a worker can spend it. |

</details>

<details>
  <summary><strong>15 engineering tools and experiments</strong></summary>

| Project | What I used it for |
| --- | --- |
| [Monty](https://sbarhanpure.com/projects/monty) | Forecast when a pull request might merge and check the forecast against what happened. |
| [Zeki](https://sbarhanpure.com/projects/zeki) | Find a past decision in a local graph and wiki. The answer points to a file and line. |
| [Harness](https://sbarhanpure.com/projects/harness) | Give a coding agent a set of files it can change. Tie the reviewer's approval to the exact commit it reviewed. |
| Team Terrain Hub | Keep the agent team's handoffs, engineering notes and shared Fleet Rules in one searchable place. |
| [GitHub governance and CI policy checker](https://sbarhanpure.com/projects/ci-policy) | Run shared pull-request checks from a pinned version so the change under review can't rewrite its own checks. |
| [Jev integration](https://sbarhanpure.com/projects/jev) | I ask a second model to flag risky changes. It can only raise the reviewer's risk rating. |
| [Dependency graph audit](https://sbarhanpure.com/projects/graph-engineering) | I checked our Graphify integration for missing dependencies and out-of-date graphs. |
| [Changed-test check](https://sbarhanpure.com/notes/evaluation) | An old test passed while its replacement was broken. The check now runs the edited tests first. |
| [Agent handoff check](https://sbarhanpure.com/notes/handoff) | It checks which live agent will receive the work and stops a handoff to the wrong session. |
| [Token-cost pilot](https://sbarhanpure.com/projects/token-cost-pilot) | Used TLA+ and ten documentation pull requests to test whether a script could wait for CI in place of a coding agent. |
| Niko activity and recovery sync | Pull workouts from Strava and recovery data from Oura and WHOOP. An interrupted import can pick up where it stopped. |
| Niko runtime and evaluations | Niko cancels stalled model streams in TypeScript. I test its answers with 50 questions about sample data. A second test gives different models the same ten issue-writing tasks. |
| Niko ops dashboard | I can see how people use Niko and when each number was last updated. |
| Terrain Advisor Channel | Connects Slack to an engineering advisor on Railway, with a scheduler and a budget service. |
| GitHub Actions trials | Tested which workflow copy runs for a pull request and which runs when it enters the merge queue. |

</details>

<details>
  <summary><strong>7 personal tools and workflows</strong></summary>

| Project | What it does |
| --- | --- |
| Claude Usage Tracker | Reads Claude Code usage on my Mac, breaks down token costs by project and alerts me near my budget. |
| Productivity Tracker | A terminal dashboard for review times, CI results, model usage and machine load across my repos. |
| GitHub Traffic Tracker | Saves daily views, clones and referral history so I can look back months later. |
| Sweet Nothings | A small Mac app that writes and schedules a personal iMessage. |
| Sandeep Brand Ops | Keeps my LinkedIn drafts, approvals and weekly results together. |
| [Engineering skills](https://github.com/sbarhanpure/anthropic-skills) | Reusable instructions for reviewing a PR, checking a product brief, writing an architecture decision and working test-first. |
| AI Principles | Field notes I use when testing prompts, designing tools and setting token budgets. |

</details>

<details>
  <summary><strong>5 sites and prototypes</strong></summary>

| Project | What I made |
| --- | --- |
| [Terrain AI Labs](https://www.terrainailabs.com) | Our company site, product walkthroughs and case studies. I also built the clickable design review. |
| [My engineering portfolio](https://sbarhanpure.com) | Case studies with diagrams, sample runs and the results of experiments, plus a clickable design draft. |
| Sunnyside Earthworks | A website concept for a local earthworks business. Four before-and-after views work with a finger or a keyboard. |
| Terrain Milestones | A private site that puts project milestones next to the evidence for each delivery. |
| Niko product previews | An interactive founder presentation, plus web previews of the product, launch artwork and teaser. |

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
