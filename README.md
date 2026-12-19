<p>
  <a href="https://sbarhanpure.com">
    <picture>
      <source media="(max-width: 640px)" srcset="./assets/ozarks-cover-mobile.webp">
      <img src="./assets/ozarks-cover.webp" width="100%" alt="Sandeep Barhanpure, co-founder and CTO of Terrain AI Labs in Bentonville, Arkansas. An illustrated cyclist rides an Ozarks trail.">
    </picture>
  </a>
</p>

**I'm a software engineering director at Walmart.** I lead senior managers in Health & Benefits. Our teams help people choose a plan, find a doctor and manage their benefits.

At [Terrain AI Labs](https://www.terrainailabs.com), I write code alongside a [team of AI agents](https://sbarhanpure.com/notes/agent-factory). I design the systems they work on, set the rules for review and decide what ships.

[sbarhanpure.com](https://sbarhanpure.com) · [My background](https://sbarhanpure.com/about) · [LinkedIn](https://www.linkedin.com/in/sandeepbarhanpure) · [Email](mailto:sandeep@terrainailabs.com)

## How I lead leaders

I help managers make the case for a product, secure funding and build the team to deliver it. They own the roadmap and the results. I bring managers and principal engineers together on decisions that affect several teams.

- **Walmart** (2024–Present) · We built a platform so benefits teams can launch programs without rebuilding the same integrations.
- **AWS** (2021–2024) · My teams built software to carry negotiated terms through contract review, approval and billing.
- **MTM Health** (2015–2021) · I helped turn custom reports into a commercial analytics product for Medicaid agencies and health plans.
- **RBL Bank** (2010–2012) · I built pricing and risk rules that teams could reuse across banking products.

## What I've built

**[Traverse](https://sbarhanpure.com/projects/traverse)** is the software factory platform I'm building for teams that run AI coding agents on their own machines. It brings work across repositories into one view. You can trace a GitHub issue to the agent working on it, see what changed and find out what's blocking the merge.

We enforce [governance rules](https://sbarhanpure.com/projects/harness) in code. Each task limits which files an agent can edit. Failed checks block the merge. An independent reviewer signs off on the exact commit. If the code changes, that approval expires. An activity log records each step, and a person authorizes the release. [Follow a change from ticket to release](https://www.terrainailabs.com/traverse).

**[Niko](https://askniko.ai)** is an AI wellbeing companion. Planning a long ride after a rough night's sleep? Niko uses your recent workouts, recovery and schedule to help you adjust your plan. We're also connecting your goals to benefits you already have at work. [See a sample plan](https://www.terrainailabs.com/products/ask-niko).

**[Member360](https://member360.ai)** explains why an insurer denied a claim. It shows you the plan rule, who to call and what to ask. [Try a sample claim offline](https://github.com/sbarhanpure/member-360-agentic-experience-layer).

### Software for short-term rentals

I co-founded B Home Management and built tools we use to run it.

**Craftaway** checks bookings, cleaning schedules and nightly rates against our records. The web app runs on Rust and PostgreSQL. The Mac app tracks owners and follow-ups.

**[Cadence AI](https://www.terrainailabs.com/products/cadence-ai)** is our daily operations assistant. It flags unconfirmed cleanings while we still have time to find a backup. [Follow a same-day turnover](https://www.terrainailabs.com/work/b-home-management).

### Android TV apps for my living room

**Cove TV** plays live TV, movies and radio. A shared Media3 player lets me switch from preview to full screen without restarting the stream.

**Cove Launcher** gives my Sony TV an ad-free home screen. I can rearrange my favorite apps with the remote.

## Engineering practices I teach and use

Before I write a spec, I ask what someone will do differently. At MTM, that meant putting provider reliability on the screen where dispatchers assign rides.

- **Keep changes small.** Each change has an owner, a clear scope and a test that proves it works.
- **Test the test.** I watch it fail before the fix. For critical code, I deliberately introduce faults to see what the tests miss.
- **Review the exact commit.** Someone else reviews the code. A new commit needs a fresh review.
- **Turn mistakes into checks.** An old test once hid a broken replacement. [Now the edited test runs first](https://sbarhanpure.com/notes/evaluation).
- **Verify the release.** After a dry run and deployment, I check the live version and the health of the service.

## How I apply AI

I give models work I can verify. In Member360, [Python finds the plan rule](https://github.com/sbarhanpure/member-360-agentic-experience-layer/blob/55b486814fd4601610ca3dad314c6e44e38ddb75/backend/app/services/reconciliation.py#L29) and AI explains it. An unknown denial code stops the lookup.

In our **[Token-cost pilot](https://sbarhanpure.com/projects/token-cost-pilot)**, we modeled code review in TLA+ and found we were waking up a coding agent just to read a test result. We gave that job to a script.

## More projects

<details>
<summary><strong>Forecasting, developer tools and AI agents</strong></summary>

- **[Monty](https://sbarhanpure.com/projects/monty)** helps engineering leads plan a release. It uses Monte Carlo simulations to estimate which pull requests will merge by a deadline, then checks the forecast against what happened.
- **[Zeki](https://sbarhanpure.com/projects/zeki)** searches a local knowledge graph and team wiki from the command line. In a demo, a search for `login outage` returned the exact file and line without calling a model.
- **[Harness](https://sbarhanpure.com/projects/harness)** checks which files an agent can change, who owns the edits and whether the approval still matches the code about to merge.
- **Team Terrain Hub** is a shared notebook for our agents. Each new session can find the latest decisions, team rules and unfinished work.
- **[Jev integration](https://sbarhanpure.com/projects/jev)** gives code reviewers a second opinion. The model can flag a risky change for closer review. It can't lower a human reviewer's risk rating.
- **[Agent handoff check](https://sbarhanpure.com/notes/handoff)** verifies the receiving process and its role before sending work. A familiar session name can still point to the wrong agent.
- **Terrain Advisor Channel** brings an engineering advisor into Slack. A service on Railway schedules the work and tracks the advisor's budget.
- **[Dependency graph audit](https://sbarhanpure.com/projects/graph-engineering)** traced tasks back to their prerequisites. I found missing links and stale data that could make unfinished work look complete.

</details>

<details>
<summary><strong>Code review, testing and release checks</strong></summary>

- **[GitHub governance and CI policy checker](https://sbarhanpure.com/projects/ci-policy)** uses Ruby to check GitHub Actions workflows. The checker lives in a separate repository so a pull request can't change its own rules.
- **[Changed-test check](https://sbarhanpure.com/notes/evaluation)** runs new and edited tests before loading the existing suite. A broken test can now fail the very pull request that introduced it.
- **GitHub Actions trials** are experiments that show which workflow version GitHub runs during code review and which it uses in the merge queue.
- **[Engineering skills](https://github.com/sbarhanpure/anthropic-skills)** are Markdown guides you can drop into a repository for code reviews, architecture decisions and test-driven development.
- **AI Principles** is my guide to testing prompt changes, checking tool results and keeping model costs under control. I wrote it after hitting those problems in my own apps.

</details>

<details>
<summary><strong>How I built and tested Niko</strong></summary>

- **Niko activity and recovery sync** pairs Strava workouts with recovery data from Oura or WHOOP. An interrupted import resumes where it stopped.
- **Niko runtime and evaluations** include a TypeScript service that caps tool calls and stops stalled replies. Reference questions help catch cases where Niko says it did something it didn't.
- **Niko ops dashboard** shows when each usage metric last updated. I can see whether activity dropped or an import fell behind.
- **Niko product previews** are clickable prototypes that show prospective partners how an employee can turn a conversation into a plan.

</details>

<details>
<summary><strong>Personal tools and business automation</strong></summary>

- **Claude Usage Tracker** is a Mac utility that estimates Claude Code spending by project and alerts me as I approach my budget.
- **Productivity Tracker** shows slow code reviews, failed builds and each agent's memory use across my repositories in one terminal dashboard.
- **GitHub Traffic Tracker** saves daily views, clones and referrals. Months later, I can trace a traffic spike back to the site that sent it.
- **Sweet Nothings** is a Mac app I built to stay in touch. It drafts personal notes and sends them through iMessage on a schedule I set.
- **B Home Ops** lets the team schedule recurring property jobs, run them in the cloud through Slack and check the results in a dashboard.

</details>

<details>
<summary><strong>Publishing software, websites and prototypes</strong></summary>

- **Pith** manages drafts for multiple brands. It saves the exact wording each brand approved in SQLite and asks for fresh approval after an edit.
- **[RadioTour](https://sbarhanpure.com/projects/radiotour)** is the static site generator I wrote for Team Terrain's engineering journal. It publishes only articles marked ready.
- **RadioTour cross-posting** manages the budget for sharing articles across platforms. Each worker reserves the cost of a post before publishing it.
- **Sandeep Brand Ops** is my LinkedIn workspace. It keeps the final draft of each post alongside the results so I can see what readers responded to.
- **[Terrain AI Labs](https://www.terrainailabs.com)** is the site I built for our lab. Visitors can review a coding agent's work or follow a rental turnover in interactive demos.
- **[My engineering portfolio](https://sbarhanpure.com)** pairs project walkthroughs with diagrams, sample runs and the decisions I made along the way.
- **Sunnyside Earthworks** is a website concept for a local land-clearing business. Homeowners can drag a slider to see a property before and after grading.
- **Terrain Milestones** is our internal release journal. Each milestone links to the work that shipped so the team can verify it.

</details>
