<h1 align="center">Anchor Browser - Cloud Automation Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Anchor Browser, cloud browser, AI agent automation, web data tasks</i></p>

<p align="center"><img src="./assets/cover.png" alt="Anchor Browser on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Launch the Installer</h2>

<p align="center">
  <a href="https://nabilfoster1.github.io/anchor-browser/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A QA automation engineer who has run Anchor Browser for about eighteen months. They use it to drive scripted browsing sessions for checkout regression checks and to pull structured data from supplier portals during weekly audits.

## Opening question

> Q: What does a normal day with Anchor Browser look like for you?
​
Most mornings start with a batch of recorded sessions I replay against staging. I open the Session Log panel, filter to the runs from overnight, and diff the captured page states. Anything that fails gets pinned and re-run in a fresh cloud browser rather than on my local machine, which keeps my desktop free.

## On the workflow

> Q: How do you start a project in Anchor Browser?

I create a workspace first, then define the target profiles in the Browser Profiles panel. Each profile carries its own cookies, viewport size, and proxy settings. Getting those right up front means every session in the workspace behaves the same way, and I am not chasing inconsistent renders later in the week.

> Q: What does the middle of a session look like?

Mid-run is mostly the Step Inspector. I pause a live session, jump to the step that drifted, and edit the selector or the wait condition inline. The live browser view stays open beside it so I can confirm the fix before resuming. That pause and edit loop saves me from full re-runs.

> Q: How do you finish and hand work off?

When a run is clean, I export the session as a replayable bundle and attach the captured artifacts from the Recordings drawer. The team consumes those bundles in CI, so my last step is tagging the run with the build number. Untagged exports get ignored by the pipeline, which took me a while to learn.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Retries | overrated, fix the selector instead |
| Viewport presets | best kept at defaults |
| Session logs | worth learning early |
| Proxy rotation | only when the target needs it |
| Wait conditions | overrated in most scripts |

## Closing question

> Q: What would you tell someone starting with Anchor Browser today?

Turn on the step-by-step screenshot capture from day one. It feels noisy at first, but when a run fails at 3 a.m. you can see the exact rendered state at each step instead of guessing. I wish someone had told me that before my first flaky week.

## Notes
​
Anchor Browser is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. Feature names and panel labels mentioned here reflect the version in use at the time of writing and may change between releases.

<!-- m:c40ff11702 -->
