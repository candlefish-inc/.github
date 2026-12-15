# Reporting a security issue to Candlefish

If you have found a weakness in something Candlefish runs, we want to hear about it, and we are grateful you took the time. Our authoritative vulnerability disclosure policy lives at [https://security.candlefish.ai/](https://security.candlefish.ai/), and our RFC 9116 contact file is published at [https://security.candlefish.ai/.well-known/security.txt](https://security.candlefish.ai/.well-known/security.txt) (canonical target: [https://candlefish.ai/.well-known/security.txt](https://candlefish.ai/.well-known/security.txt)).

## Who can report

Anyone. You do not need an account. If you report through the web form on [https://security.candlefish.ai/](https://security.candlefish.ai/) you can stay anonymous by leaving the email field blank; if you want us to be able to write back or credit you, give us an email address.

## How to report

Use the [embedded form on security.candlefish.ai](https://security.candlefish.ai/). It sends your report directly to our live vulnerability disclosure inbox at HackerOne, and HackerOne's own terms, shown on the form, apply to what you submit there. The form does not take file attachments.

You can also write to [security@candlefish.ai](mailto:security@candlefish.ai), which reaches three people. Tell us what you found, where, the steps to repeat it, and what you think the impact is. A short, clear report is better than a long one.

For public repositories under [github.com/candlefish-inc](https://github.com/candlefish-inc) and [github.com/aspenas](https://github.com/aspenas), you may also open a private report from the **Report a vulnerability** button under the repository's Security tab. Do not report undisclosed security issues in public GitHub issues, discussions, or pull requests.

## What is covered

We accept a report about anything you believe is ours. We can authorize testing only of systems that Candlefish, Inc. owns and operates itself. Today those systems are:

- `https://security.candlefish.ai/` — the disclosure policy page and its redirects (`https://security.candlefish.ai/.well-known/security.txt`) to `https://candlefish.ai/.well-known/security.txt`.
- `https://candlefish.ai/` — the public site (`/`, `/soundline/`, `/privacy/`, `/assets.json`, `/anchor.json`, and `/instruments/{id}`), its signed machine-readable documents (`/manifest.json`, `/facts.json`, `/index.md`, `/soundline.md`, `/auth.md`, `/privacy.md`, `/llms.txt`, `/llms-full.txt`, `/openapi.json`, and `/.well-known/*`), its public stateless JSON-RPC endpoints (`POST /mcp` and `POST /a2a`), and the Sounding challenge and public append-only log (`/soundings.json`).

Some properties are operated separately and are outside this program, and we cannot authorize testing of them: `www.candlefish.ai` and separately operated software products on other subdomains or passthrough paths. Specific paths on `candlefish.ai` are answered by separately operated services and are outside it too: `/api/meetings/webhook*` and `/.well-known/acme-challenge/*`. Non-exact paths beginning `/security.txt` or `/.well-known/security.txt` return 404 and are not part of any service. Systems run by other companies, including our vendors (such as Cloudflare, GitHub, HackerOne, and external transparency logs), are also outside this program.

If you are not sure whether something is ours to authorize, ask us at `security@candlefish.ai` before you test it.

## What we promise

We consider security research done in good faith to be authorized, and we will not bring legal action against you or report you for it, including for bypassing technological measures we use to protect the systems in scope. We waive any restriction in our own terms of service or acceptable use policies that conflicts with the standard for good faith security research outlined here. If someone else brings legal action against you for research done within this policy, we will take steps to make it known that you acted in good faith. This applies to research done while this program is active. We cannot authorize testing of systems we do not own or host, and a third party is not bound by this promise.

By good faith we mean testing, investigation or correction of a security flaw carried out to avoid harm to people and used mainly to make the affected systems safer. Research done to extort, or that ignores this policy, is not covered.

We will credit you if you want credit and you are first to report a valid issue.

## What we ask of you

Stop and tell us if you are unsure what your testing might do to a system. If you think you caused damage, report what you have and ask before going further. Do not move, attempt to move, or connect to any money, bank or custodian account. If you come across personal data or confidential information that is not yours, stop testing, do not keep or share it, delete any copy you hold, and tell us the type of information, without attaching the data itself. Do not buy, ask for, or use anyone else's login credentials. Do not use a vulnerability to threaten us or demand anything. If you suspect an endpoint, rate gate, or daily certificate cap lacks enforcement, send us your reasoning and a few requests, not thousands, and do not flood the public Sounding log. You are responsible for the accuracy of anything you send us, including anything written or tested with an AI tool, and we ask that automated tools run under a person's real-time supervision.

## Research done with AI agents

Research done with AI agents is welcome here. It is covered by the promise above on the same terms as any other research, and we ask four things of it.

A person supervises the agents while they run and checks every finding before it reaches us. The agents keep to about 5 requests a second to any one host and 2 connections at a time, and back off when a system answers 429 or a 5xx error, pausing before they try again. Before a report reaches us, a person has run its steps or its proof of concept and seen them work; output from a scanner or a model that nobody has verified will be closed. And live credentials and other people's data stay out of your models. If your agents come across personal data or confidential information that is not yours, the rule above applies in full: stop testing, do not keep or share it, delete any copy you hold, and tell us the type of information without attaching the data itself.

Our own agents work to these limits when we test another company's systems, unless that company sets its own.

## What is out of bounds

Reading, changing or destroying other people's data. Denial of service or anything that floods our systems or exhausts public Sounding log quotas. Social engineering of anyone, including phishing and opening support requests. Physical attacks on offices or equipment. Testing of systems run by other companies, including our vendors. Reports that only describe missing hardening with no demonstrated impact are, in HackerOne's words, "closed as invalid except in rare circumstances demonstrating clear security impact". We use HackerOne's standard list of ineligible findings for this.

## What to expect, and when

We aim to acknowledge your report within 48 hours, and we aim to tell you whether we accept it within five business days. We will keep you informed until it is closed and aim to close within thirty business days. These are aims, not guarantees. Business days count Monday to Friday including holidays, the way HackerOne counts them.

If you intend to publish what you found, say so at the start of your report, and we will coordinate timing with you so there are no surprises.

## No bounty

We do not pay rewards. We credit researchers who ask for credit.

## Authoritative policy and entity identification

This organization default file mirrors our published policy at [https://security.candlefish.ai/](https://security.candlefish.ai/) (Version of December 7, 2026); the version in force at [https://security.candlefish.ai/](https://security.candlefish.ai/) when you report is the one that governs. RFC 9116 contact files: [https://security.candlefish.ai/.well-known/security.txt](https://security.candlefish.ai/.well-known/security.txt) and [https://candlefish.ai/.well-known/security.txt](https://candlefish.ai/.well-known/security.txt).

Corporate entity identification: Candlefish, Inc. is affiliated under common leadership with Candlefish.ai LLC (d/b/a Highline, Colorado Secretary of State ID 20251819355); public repositories are maintained at [github.com/candlefish-inc](https://github.com/candlefish-inc) and [github.com/aspenas](https://github.com/aspenas).
