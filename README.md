<p align="center">
  <img src="https://github.com/Rahozin-Dmytro/Rahozin-Dmytro/blob/main/assets/logo.png?raw=true" alt="Dmytro Rahozin" />
</p>

# Hi, I'm Dmytro 👋

**QA Engineer** moving into **test automation**. I test web and mobile apps and APIs, and I build automated suites that run in CI.

📍 Ukraine · Remote (Europe) · 🗣 Ukrainian (native), English (B2)

## 🚀 Featured projects

### [toolshop-playwright-demo](https://github.com/Rahozin-Dmytro/toolshop-playwright-demo)
UI + API test automation with **Playwright and TypeScript** for [Toolshop](https://github.com/testsmith-io/practice-software-testing),
a demo web shop built for testers. The app runs locally in **Docker**.

- 174 tests: catalog, cart, checkout and payments, sign-in and roles, REST API, read-only database checks
- Test design in a table: each case has a requirement and is linked to its test by an annotation
- Registry of 67 bugs (6 High, 30 Medium), 63 of them reproduced on the live app; known bugs stay as `test.fixme` with the correct expectation
- Custom fixtures, Page Objects, setup and cleanup through the API, no fixed waits
- **GitHub Actions**: lint and typecheck first, tests in 2 shards with their own copy of the app,
  one HTML report on [GitHub Pages](https://rahozin-dmytro.github.io/toolshop-playwright-demo/)
- AI layer for **Claude Code**: rules, skills, a reviewer subagent and hooks that block forbidden patterns

[![Tests](https://github.com/Rahozin-Dmytro/toolshop-playwright-demo/actions/workflows/tests.yml/badge.svg)](https://github.com/Rahozin-Dmytro/toolshop-playwright-demo/actions/workflows/tests.yml)

### [toolshop-appium-demo](https://github.com/Rahozin-Dmytro/toolshop-appium-demo)
Mobile UI test automation with **Appium 3, WebdriverIO and TypeScript** for the Toolshop Android app (React Native),
the mobile version of the same shop.

- 42 tests: sign-in, catalog, search and filters, cart, checkout, invoices and favorites
- Registry of 19 bugs; 9 of them are kept as `it.skip` tests with the correct expectation
- Page Objects, users created through the API, a clean app for every test, no fixed waits or retries
- **GitHub Actions**: lint, typecheck and secret scan first, then 2 shards, each with its own Android emulator,
  one Allure report on [GitHub Pages](https://rahozin-dmytro.github.io/toolshop-appium-demo/)
- The same AI layer for **Claude Code**, adapted to mobile tests

[![CI](https://github.com/Rahozin-Dmytro/toolshop-appium-demo/actions/workflows/ci.yml/badge.svg)](https://github.com/Rahozin-Dmytro/toolshop-appium-demo/actions/workflows/ci.yml)

## 🛠 Tools

**Automation**

![Playwright](https://img.shields.io/badge/-Playwright-000?style=for-the-badge&logo=playwright&logoColor=2EAD33)
![Appium](https://img.shields.io/badge/-Appium-000?style=for-the-badge&logo=appium&logoColor=EE376D)
![WebdriverIO](https://img.shields.io/badge/-WebdriverIO-000?style=for-the-badge&logo=webdriverio&logoColor=EA5906)
![TypeScript](https://img.shields.io/badge/-TypeScript-000?style=for-the-badge&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/-JavaScript-000?style=for-the-badge&logo=javascript&logoColor=FFFF00)

**CI/CD and infrastructure**

![Jenkins](https://img.shields.io/badge/-Jenkins-000?style=for-the-badge&logo=jenkins&logoColor=D24939)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-000?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![Docker](https://img.shields.io/badge/-Docker-000?style=for-the-badge&logo=docker&logoColor=2496ED)
![Git](https://img.shields.io/badge/-Git-000?style=for-the-badge&logo=git&logoColor=F05032)

**Manual testing and tooling**

![Postman](https://img.shields.io/badge/-Postman-000?style=for-the-badge&logo=postman&logoColor=EF5B25)
![Jira](https://img.shields.io/badge/-Jira-000?style=for-the-badge&logo=jira&logoColor=47C5FB)
![TestRail](https://img.shields.io/badge/-TestRail-000?style=for-the-badge&logo=testrail&logoColor=65C179)
![MySQL](https://img.shields.io/badge/-MySQL-000?style=for-the-badge&logo=mysql&logoColor=47C5FB)
![DevTools](https://img.shields.io/badge/-DevTools-000?style=for-the-badge&logo=googlechrome&logoColor=FFF)

## 📚 More work

- [playwright-demo](https://github.com/Rahozin-Dmytro/playwright-demo): my first Playwright + TypeScript suite: UI tests
  ([saucedemo](https://www.saucedemo.com)), API tests ([dummyjson](https://dummyjson.com)), CI on GitHub Actions and Jenkins in Docker
- [TestCases](https://github.com/Rahozin-Dmytro/TestCases): manual test cases for the Conduit app

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-000?style=for-the-badge&logo=linkedin&logoColor=0077B5)](https://www.linkedin.com/in/dmytro-rahozin/)
[![Telegram](https://img.shields.io/badge/-Telegram-000?style=for-the-badge&logo=telegram&logoColor=26A5E4)](https://t.me/DmytryiR)
