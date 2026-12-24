<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="100%" alt="Dharmik L., Senior QA Engineer. I don't approve a workflow because a success message appeared. I check what was saved, who else can reach it, and what happens after it fails.">
  </picture>
</p>

I'm Dharmik, a senior QA engineer. I test by hand and with automation, in the browser, at the API
and on the phone. A list of job titles says little about how someone tests, so this page shows the
method first and the history last.

## What I look at before I call something tested

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/habits-dark.svg">
    <img src="assets/habits-light.svg" width="100%" alt="Six habits: the stored record, the second path, after it goes wrong, bad input, every role, the API on its own. Each one is written out below.">
  </picture>
</p>

<details>
<summary>The six habits as text</summary>

1. **The stored record.** I read back what was saved and compare it with what was entered. The message on the screen is not the evidence.
2. **The second path.** When an action is protected, I look for the other way to reach it, such as an export or a bulk action. That is where a permission check tends to be missing.
3. **After it goes wrong.** Part of every exploratory session goes on what a user does next: back button, refresh, retry, a second tab.
4. **Bad input.** Invalid and incomplete values, the cases a developer does not type in when checking their own form.
5. **Every role.** Each user role against each action, compared side by side.
6. **The API on its own.** API tests stay apart from the browser tests, so a failure lands on the right side before anyone spends time on it.

</details>

## How I cover a module

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/directions-dark.svg">
    <img src="assets/directions-light.svg" width="100%" alt="Six directions for every module: happy path, negative, edge case, role boundary, UI/UX and integration.">
  </picture>
</p>

My [testcase-generator](https://github.com/dharmik-qa/testcase-generator) writes the first draft of
this. It crawls a staging site as each user role and writes cases in these six directions for every
module, from the pages it actually found. The output is a draft for a person to review.

## What you get at the end of a release

The same short report every time. It says what was tested, what failed, what is still untested, and
whether I would recommend deploying. My [release-gate-qa](https://github.com/dharmik-qa/release-gate-qa)
project turns that into one of three answers:

| Answer | When |
| --- | --- |
| **READY** | The checks ran and the evidence supports shipping |
| **NOT READY** | Something failed, and the report shows what and where |
| **INSUFFICIENT EVIDENCE** | Not enough was checked to say either way, so it does not guess |

It runs against staging only. Unknown hosts are denied and production writes are refused in code.

## Open the code

Client code is private. These three are my own, built to show how I put a suite together.

| Repository | Open it if you want to see | Build |
| --- | --- | --- |
| [release-gate-qa](https://github.com/dharmik-qa/release-gate-qa) | How a release decision is reached from evidence | [![qa](https://github.com/dharmik-qa/release-gate-qa/actions/workflows/qa.yml/badge.svg)](https://github.com/dharmik-qa/release-gate-qa/actions/workflows/qa.yml) |
| [testcase-generator](https://github.com/dharmik-qa/testcase-generator) | Test cases written from a crawl of the real pages, per user role | |
| [qa-automation-framework](https://github.com/dharmik-qa/qa-automation-framework) | Web, API and mobile automation in one project, with drivers for iPhone and Android and one saved sign-in per role | [![tests](https://github.com/dharmik-qa/qa-automation-framework/actions/workflows/tests.yml/badge.svg)](https://github.com/dharmik-qa/qa-automation-framework/actions/workflows/tests.yml) |

## Where I have done this

| Product | Domain | My part |
| --- | --- | --- |
| [Infineo](https://infineo.ai/) | Insurance | Automated tests for the GraphQL APIs, the SDK, the web application and the mobile apps, with the regression checks running in CI/CD |
| Plaitio | AI-powered learning | Tested the personalised learning workflows on web and mobile, with GraphQL checks on the service underneath the screens |
| American Senior Direct | Lead management CRM | REST API and browser regression tests, with the coverage taken to mobile through BrowserStack |
| [FairStack](https://fairstack.ai/) | AI studio | Tested the generation workflows for images, video, voice and music on the web app |
| Simform | Enterprise applications | Led QA for dashboards, admin panels with several user roles and the microservices behind them |
| Cognizant | Enterprise web applications | Test cases from user stories, smoke and regression cycles on every build, Selenium scripts for the repeat checks |

On the client projects I built the frameworks from scratch. Moving the repeat manual checks into
regression suites cut release validation time by 60 to 70%.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/matrix-dark.svg">
    <img src="assets/matrix-light.svg" width="100%" alt="Which tools I used on which project, drawn as a table of dots. The same information is in the table below.">
  </picture>
</p>

<details>
<summary>The dots as a table</summary>

| Project | Playwright | Cypress | Selenium | Cucumber, Gherkin | REST Assured | BrowserStack | Jenkins | TestRail |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Infineo | yes | yes | | yes | yes | yes | | yes |
| Plaitio | yes | yes | | | yes | yes | | |
| American Senior Direct | yes | yes | | | yes | yes | | |
| Simform | | yes | yes | | | | yes | |
| Cognizant | | | yes | | | | | |

</details>

## Tools

| For | I use |
| --- | --- |
| Browser automation | Playwright with TypeScript, Cypress, Selenium WebDriver with Java |
| Behaviour-driven | Cucumber and Gherkin |
| API | REST Assured, Postman, GraphQL checks |
| Mobile | Appium, BrowserStack on iOS and Android |
| CI/CD | Jenkins, GitHub Actions |
| Cases and defects | TestRail, Jira, Linear |
| Performance and security | JMeter, Burp Suite |
| Languages | TypeScript, JavaScript, Java, Python |

## Background

Cognizant from January 2019 to June 2022, then Simform until March 2024, where I led QA. Independent
since February 2024. On Upwork I'm Top Rated Plus, with a 100% Job Success score over 2,787 hours.
