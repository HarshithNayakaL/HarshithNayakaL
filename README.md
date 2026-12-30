# Harshith Nayaka L

I build AI products end to end: the idea, the agents, the backend and the interface people use.

I'm an AI engineer in Bengaluru, India. At DemandNXT I lead AI engineering across six B2B brands. On my own time I build products, and the part I care about most is the gap between a good demo and something people can rely on.

These two cover most of what I'm working on.

## OpenReachOut

In active development · private repo · [read the case study](https://harshith-nayaka-l-portfolio.vercel.app/work/openreachout)

Describe who you want to reach in plain words. OpenReachOut researches the web for people who fit, looks up and checks their contact details, and drafts a personal first email to each one.

The mistakes that hurt in outbound are paying for lookups nobody wanted and sending email nobody read. So paid searches run under a spending ceiling you approve first, and no email goes out until you confirm it. When the AI finds a name on a web page, code checks that the name is really there.

**Where it stands:** it runs today as a single-owner workspace. I'm still testing how reliably it fills a list, so I make no accuracy claims yet.

**Built with:** Rust compiled to WebAssembly, TypeScript, React, Cloudflare Workers.

## Octo

Open source · [code](https://github.com/HarshithNayakaL/octo) · [case study](https://harshith-nayaka-l-portfolio.vercel.app/work/octo)

A research workspace that checks its own citations. Give it a question and it asks what you need, plans the work, sends agents to the web and comes back with a cited report.

Then code, not the model, opens the cited pages and marks each claim it checks as supported, partly supported or not found. You can question the report, ask Octo to argue against it, or refresh it later and see what changed, by typing or by voice.

**Where it stands:** a self-hosted starter for one workspace, not a multi-tenant product. The hosted version runs on Google's Gemini. The OpenAI Agents API path is built, but so far tested only against mocked responses.

**Built with:** TypeScript, React, Express, Postgres, Gemini, OpenAI Agents API.

## Claude skills

I turn the know-how I keep reusing into skills that Claude can load. All five are open source.

- **[ui-ux-taste](https://github.com/HarshithNayakaL/ui-ux-taste-skill):** shows you real interfaces to react to, then settles on one frontend stack and a wireframe.
- **[universal-ui-ux](https://github.com/HarshithNayakaL/ui-ux-taste-skill/tree/main/universal-ui-ux):** takes that direction through the build, then audits the result at phone and desktop widths.
- **[linkedin-boost](https://github.com/HarshithNayakaL/linkedin-algorithm-source):** LinkedIn advice drawn from what LinkedIn Engineering has published, with folklore labelled as folklore.
- **[x-algorithm-boost](https://github.com/HarshithNayakaL/x-algorithm-source):** audits X accounts and scores posts using weights and filters read from the open-source ranking code.
- **[humanizer](https://github.com/HarshithNayakaL/humanizer-claude-skill):** scores how human a draft reads and rewrites the parts that sound like AI, without inventing facts.

## How I build

- **Start with the expensive mistake.** I work out what costs the most when the AI is wrong, and design around that first.
- **Let the model do the work and code make the call.** Limits, checks and permissions live in code, where a confident answer can't talk its way past them.
- **Say what isn't proven.** If something is untested or unfinished, I write that down next to the feature.

## Get in touch

[Portfolio](https://harshith-nayaka-l-portfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/harshithnayakal) · [harshith28124@gmail.com](mailto:harshith28124@gmail.com)
