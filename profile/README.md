<div align="center">

# ByteGigs Labs

### We do not just build. We solve.

**A Kenyan software lab building secure, practical tools for real problems, in the open.**

[Website](https://bytegigslabs.com) · [Email](mailto:info@bytegigslabs.com) · [Our projects](#what-we-build) · [Join us](#build-with-us)

</div>

---

## Welcome

Thanks for stopping by. ByteGigs Labs is a team of builders who start with a problem people actually have, not a technology looking for a use. Most of our work begins in Kenya, with the people around us: health facilities losing money to rejected claims, clinics running out of medicine while another shelf lets it expire, freelancers whose payments get frozen, families targeted by M-PESA scams, and developers fighting M-PESA's API to take a payment. We build the tool, test it properly, and share the code.

If you care about building things that matter, and building them well, you're welcome here.

## What we build

### Health

| Project | What it does | Stack |
|---|---|---|
| [**Hakiki**](https://github.com/ByteGigs-Labs/hakiki-claims) | Checks SHA health insurance claims **before** submission, names the exact rule a claim breaks, and proves the fix. 🏆 1st place, Basix Market Hackathon 2026. | Python · MeTTa · FastAPI · React |
| [**TibaFlow**](https://github.com/ByteGigs-Labs/TibaFlow) | Predicts medicine stockouts weeks ahead from plain SMS reports sent from any phone, and moves near-expiry stock between nearby clinics before it is wasted. Built for Code for Change 2026. [Live demo](https://bytegigs-labs.github.io/TibaFlow/) | JavaScript · SMS · esbuild |

### Payments and M-PESA

| Project | What it does | Stack |
|---|---|---|
| [**daraja-openapi**](https://github.com/ByteGigs-Labs/daraja-openapi) | An open OpenAPI 3.1 specification for Safaricom's Daraja (M-PESA) API, checked against the sandbox every night, with clients for TypeScript, Python, PHP, Kotlin and Swift, and a local mock that sends real callbacks. [Docs](https://bytegigs-labs.github.io/daraja-openapi/) | OpenAPI · TypeScript · Python · PHP · Kotlin · Swift |
| [**Daraja Mock Server**](https://github.com/ByteGigs-Labs/daraja-mock-action) | A GitHub Action that runs the Daraja mock in CI, so you can test STK Push, payouts and every failure case without sandbox keys. [Marketplace](https://github.com/marketplace/actions/daraja-mock-server) | GitHub Actions · Node.js |
| [**Kweli**](https://github.com/ByteGigs-Labs/kweli) | An AI agent that gives freelancers a verifiable paper trail for every PayPal payment, so compliance reviews and disputes have answers ready. [Live demo](https://kweli-web.onrender.com) | FastAPI · PostgreSQL · React · PayPal APIs |
| [**Ngoja**](https://github.com/ByteGigs-Labs/Ngoja) | An offline scam-message checker for M-PESA users. It explains every warning, and nothing leaves the phone. [Live app](https://ngoja.vercel.app/) | TypeScript · React · PWA |

### Developer security

| Project | What it does | Stack |
|---|---|---|
| [**DevShield CLI**](https://github.com/ByteGigs-Labs/DevShield-CLI) | One command to scan a web project for security issues, misconfigurations and performance problems, with reports and safe auto-fixes. | Python |

**Install the Daraja clients**

| Language | Package |
|---|---|
| TypeScript | [`npm install @bytegigs/daraja`](https://www.npmjs.com/package/@bytegigs/daraja) |
| Python | [`pip install bytegigs-daraja`](https://pypi.org/project/bytegigs-daraja/) |
| PHP | [`composer require bytegigs/daraja`](https://packagist.org/packages/bytegigs/daraja) |
| Mock server | [`npx @bytegigs/daraja-mock`](https://www.npmjs.com/package/@bytegigs/daraja-mock) |

Kotlin and Swift build from the [repository](https://github.com/ByteGigs-Labs/daraja-openapi) today; Kotlin is coming to Maven Central.

## How we work

- **Security first.** Secrets never go in code, data is handled as if it were our own, and every project is built with the threat model in mind.
- **Real problems, real users.** We talk to the people a tool is for before we build it, and we design for the phone, the slow connection and the busy moment.
- **Explain, don't just decide.** Our tools show *why*: the rule, the evidence, the source. Users can check our work.
- **Tested and honest.** Code is reviewed and tested before it merges, and every project documents its limitations as clearly as its features.
- **Open by default.** Our projects are open source, under the MIT or Apache 2.0 licence.

## Build with us

We welcome developers, designers, security researchers, technical writers and domain experts (health billing, pharmacy supply, payments, compliance). Students and early-career builders are welcome too. Everyone starts somewhere, and good reviews are how we all get better.

**Getting started**

1. **Pick a project** from the tables above and read its README to run it locally.
2. **Find an issue.** Look for issues labelled `good first issue` or `help wanted`, or open one to suggest an improvement.
3. **Say hello first** for anything larger than a small fix, by commenting on the issue so we can agree on the approach before you write code.
4. **Open a pull request** from a branch in your fork, with a clear description of what changed and why.

**Our standards for contributions**

- One focused change per pull request, with tests for new behaviour.
- Clear, descriptive commit messages.
- All checks pass: tests, linting and dependency audits.
- No secrets, credentials or real personal data anywhere: use synthetic data for tests and demos.
- At least one review before merging. We review the code, never the person.

## Our community standards

We expect everyone to be respectful, patient and constructive. Disagree with ideas, not people. Harassment, discrimination or personal attacks of any kind are not tolerated, and maintainers will remove contributions or contributors who don't follow these standards.

## Reporting a security issue

Please **do not** open a public issue for a security vulnerability. Reach out to us with the details and steps to reproduce. We'll acknowledge your report and keep you updated while we fix it.

## Get in touch with our technical team

- ✉️ [Lead Frontend Developer & Security](mailto:giathidaniel252@gmail.com)
- ✉️ [Lead Backend Developer & DevOps](mailto:oluwaseyiolukosi7@gmail.com)


<div align="center">

**Built with precision. Delivered with purpose.**

</div>
