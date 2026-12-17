# SRE for AI-ML Systems · Free Live Sessions

Measure what users feel, alert only on real burns, and stop the bleeding first.

Free live sessions with Emmanuel N. ([Transformed 2 Succeed](https://transformed2succeed.com)).

**When a live session is scheduled, I will let you know.** To stay in the loop, subscribe to the YouTube channel **Build with Emmanuel** or join our community group on [WhatsApp](https://whatsapp.com/channel/0029VbDPpGUG8l5LTOJB0F2H). Bring your questions: every session ends with live Q&A.

## Watch the recordings

Missed a session or want to watch it again? Recordings are added here after each live session.

| Date | Recording |
|---|---|
| _Coming after the first session_ | |

## Prerequisites: set up your computer

No IT experience needed. Before you start, watch the setup video for your computer.
It installs Git, Python and VS Code, one click at a time.

| Your computer | Video | Length |
|---|---|---|
| Mac | [How to Install Git, Python and Visual Studio Code on Mac](https://www.youtube.com/watch?v=8ZIiXg4XOY0) | about 16 min |
| Windows | [How to Install Git, Python and Visual Studio Code on Windows](https://www.youtube.com/watch?v=f091sbQSv7I) | about 28 min |

More setup videos: [youtube.com/@BuildWithEmmanuelN](https://www.youtube.com/@BuildWithEmmanuelN).

## Set up your lab (do this before you join)

Want to code along? Follow **[SETUP.md](SETUP.md)**. It takes about 15 minutes, once, and works on any computer (or right in your browser with GitHub Codespaces).

## Downloads

Everything you need is in the [`downloads`](downloads) folder:

| File | What it is |
|---|---|
| [05_SRE_for_AI_ML_Systems_Free_Live_Session.pdf](downloads/05_SRE_for_AI_ML_Systems_Free_Live_Session.pdf) | The session slides (PDF) |
| [05_SRE_for_AI_ML_Systems_SETUP_GUIDE.pdf](downloads/05_SRE_for_AI_ML_Systems_SETUP_GUIDE.pdf) | The setup guide (PDF version of SETUP.md) |
| [sre-for-ai-ml-lab.zip](downloads/sre-for-ai-ml-lab.zip) | The lab files (unzip, then follow SETUP.md) |


## What you'll learn

1. **Measure What Users Feel**: Define SLIs and SLOs, see why averages lie, and catch a model that is up but wrong.
2. **Spend the Error Budget**: Turn the SLO into a monthly budget and build alerts that page only on real burns.
3. **When It Breaks**: Run a game day: two incidents, two rollbacks and a blameless postmortem.

## Three things to remember

- **If users feel it, measure it**: Up, fast, right. Percentiles, not averages. A quality SLI for the model.
- **Alert on burn, not on blips**: Budget = (1 − SLO) × window. Two windows must agree. Page fast, ticket slow.
- **Stop the bleeding first**: Confirm, what changed, roll back, verify. Then a blameless postmortem.

## Try it yourself

To get the lab files, download **[sre-for-ai-ml-lab.zip](downloads/sre-for-ai-ml-lab.zip)** from the downloads folder (see [SETUP.md](SETUP.md)).

**Module 1 · Measure What Users Feel**: Ship a wrong model. Watch only one SLI notice.

```bash
python3 deploy.py v3
python3 load.py --requests 300 && python3 sli.py --last 300
```

**Module 2 · Spend the Error Budget**: A bad deploy in the last 40 minutes

```bash
python3 simulate.py bad-deploy && python3 budget.py
```

**Module 3 · When It Breaks**: Incident 2: everything looks fine…

```bash
bash .lab/incident.sh 2
python3 sli.py --last 300
python3 deploy.py --history
python3 deploy.py v1 && python3 load.py --requests 300
```

## All free live sessions

A different course every session. New dates are announced on YouTube and WhatsApp.

| Course |
|---|
| [Linux for AI-ML Systems](https://github.com/Here2ServeU/live-linux-for-ai-ml) |
| [Python for AI-ML](https://github.com/Here2ServeU/live-python-for-ai-ml) |
| [Zero to AI-ML Systems Engineering](https://github.com/Here2ServeU/live-zero-to-ai-ml) |
| [DevOps for AI-ML Systems](https://github.com/Here2ServeU/live-devops-for-ai-ml) |
| **SRE for AI-ML Systems** (you are here) |
| [GPU Optimization for AI-ML Systems](https://github.com/Here2ServeU/live-gpu-optimization-for-ai-ml) |
| [FinOps for AI-ML Systems](https://github.com/Here2ServeU/live-finops-for-ai-ml) |
| [AI Agent Operations](https://github.com/Here2ServeU/live-ai-agent-operations) |

## Want the full course?

The membership gives you **all 8 courses, every module and every lab, for $49/month**, plus a live session every month where we build something together.

**[Join at transformed2succeed.com](https://transformed2succeed.com)**
