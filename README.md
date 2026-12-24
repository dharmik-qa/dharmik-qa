<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Dharmik L., Senior QA Engineer. Manual and automation testing for web, API and mobile. 7+ years in QA, 2,787 hours on Upwork, 100% Job Success, Top Rated Plus.">
</p>

Hi, I'm Dharmik. I test products by hand and with automation, across the browser, the API and the
phone. I started on enterprise web applications at Cognizant, led QA at Simform, and since 2024
I've worked independently on SaaS and e-commerce products, among them insurance, CRM and AI platforms.

What I care about most: checking the stored record and not only the message on the screen, and
trying every role against the things it should not be able to do.

## Where the years went

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
    <img src="assets/timeline-light.svg" width="100%" alt="Timeline. Cognizant, January 2019 to June 2022. Simform, July 2022 to March 2024. Independent through Upwork, February 2024 to today.">
  </picture>
</p>

## Products I've tested

| Product | Domain | My part |
| --- | --- | --- |
| [Infineo](https://infineo.ai/) | Insurance | Automated tests for the GraphQL APIs, the SDK, the web application and the mobile apps, with the regression checks running in CI/CD |
| Plaitio | AI-powered learning | Tested the personalised learning workflows on web and mobile, with GraphQL checks on the service underneath the screens |
| American Senior Direct | Lead management CRM | REST API and browser regression tests, with the coverage taken to mobile through BrowserStack |
| [FairStack](https://fairstack.ai/) | AI studio | Tested the generation workflows for images, video, voice and music on the web app |
| [Mani AI](https://maniai.com/) | AI videos and ads | Tested the path from a pasted website link to finished videos and ads |
| Simform | Enterprise applications | Led QA for dashboards, admin panels with several user roles and the microservices behind them |
| Cognizant | Enterprise web applications | Test cases from user stories, smoke and regression cycles on every build, Selenium scripts for the repeat checks |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/matrix-dark.svg">
    <img src="assets/matrix-light.svg" width="100%" alt="Which tools I used on which project, drawn as a table of dots. The same information is in the table below.">
  </picture>
</p>

<details>
<summary>The chart as a table</summary>

| Project | Playwright | Cypress | Selenium | Cucumber, Gherkin | REST Assured | BrowserStack | Jenkins | TestRail |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Infineo | yes | yes | | yes | yes | yes | | yes |
| Plaitio | yes | yes | | | yes | yes | | |
| American Senior Direct | yes | yes | | | yes | yes | | |
| FairStack | yes | | | yes | | | | |
| Mani AI | yes | | | | | | | |
| Simform | | yes | yes | | | | yes | |
| Cognizant | | | yes | | | | | |

</details>

On the client projects I built the frameworks from scratch. Moving the repeat manual checks into
regression suites cut release validation time by 60 to 70%.

## Code you can open

Client code is private, so these are projects of my own that show how I structure a suite.

| Repository | What it does | CI |
| --- | --- | --- |
| [release-gate-qa](https://github.com/dharmik-qa/release-gate-qa) | Answers one question before a release: is it safe to ship, and what is the evidence? | [![qa](https://github.com/dharmik-qa/release-gate-qa/actions/workflows/qa.yml/badge.svg)](https://github.com/dharmik-qa/release-gate-qa/actions/workflows/qa.yml) |
| [testcase-generator](https://github.com/dharmik-qa/testcase-generator) | Crawls a staging site as each user role and writes test cases from the pages it actually found, in six directions per module | |
| [qa-automation-framework](https://github.com/dharmik-qa/qa-automation-framework) | Web, API and mobile automation in one project, with drivers for iPhone and Android and one saved sign-in per user role | [![tests](https://github.com/dharmik-qa/qa-automation-framework/actions/workflows/tests.yml/badge.svg)](https://github.com/dharmik-qa/qa-automation-framework/actions/workflows/tests.yml) |

### How the release gate reaches its verdict

```mermaid
flowchart TD
    S[Staging site] --> C[Crawl as each user role]
    C --> M[Map of the app]
    M --> T[Test cases in six directions<br/>per module]
    M --> P[Read-only security probes]
    T --> V{Verdict}
    P --> V
    V --> R1([READY])
    V --> R2([NOT READY])
    V --> R3([INSUFFICIENT EVIDENCE])
```

It only runs against staging. Unknown hosts are denied and production writes are refused in code.
The six directions are happy path, negative, edge case, role boundary, UI/UX and integration.

## Toolbox

| Area | Tools |
| --- | --- |
| Browser automation | Playwright with TypeScript, Cypress, Selenium WebDriver with Java |
| Behaviour-driven | Cucumber and Gherkin |
| API | REST Assured, Postman, GraphQL checks |
| Mobile | Appium, BrowserStack on iOS and Android |
| CI/CD | Jenkins, GitHub Actions |
| Cases and defects | TestRail, Jira, Linear |
| Performance and security | JMeter, Burp Suite |
| Languages | TypeScript, JavaScript, Java, Python |

## On Upwork

Top Rated Plus, with a 100% Job Success score over 2,787 hours.
