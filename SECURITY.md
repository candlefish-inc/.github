# Reporting a security issue to Candlefish

If you've found a weakness in something Candlefish runs, please tell us. We're grateful you took the time.

## How to report

Anyone can report, and you don't need an account. Tell us what you found, where, the steps to repeat it, and what you think the impact is. Short and clear is better than long.

- Use [our report form](https://hackerone.com/59d138bc-c6af-48f0-84b4-9ddc86ace2d5/embedded_submissions/new?locale=en). It opens at HackerOne, a security reporting service, and HackerOne's own terms, shown there, apply to what you submit. It takes no attachments. If you leave the email field blank, we won't know who you are, though HackerOne still sees your IP address.
- Or write to security@candlefish.ai, which reaches three people.
- For public repositories under [github.com/candlefish-inc](https://github.com/candlefish-inc) and [github.com/aspenas](https://github.com/aspenas), you may also open a private report from the **Report a vulnerability** button under the repository's Security tab. Do not report undisclosed security issues in public GitHub issues, discussions, or pull requests.

AI agents working under a person's direction read reports first, and a person answers for every reply. If you want an answer or credit, give us an email address.

## What is covered

We accept a report about anything you believe is ours. We can authorize testing only of systems that Candlefish, Inc. owns and operates itself. Today those systems are:

- `https://security.candlefish.ai/`: this page, also at `/policy.md`, its `/robots.txt` and `/sitemap.xml`, and its redirects to `https://candlefish.ai/.well-known/security.txt`.
- `https://www.candlefish.ai/`: a redirect to `https://candlefish.ai/`.
- `https://candlefish.ai/`, at these addresses:
  - pages, with or without the last slash: `/`, `/stage/`, `/soundline/`, `/descent/`, `/35876` and `/privacy/`, and the files these pages load from `candlefish.ai`, including `/front/*`, `/35876/*` and `/descent/next-keeper/*`
  - signed documents: `/index.md`, `/soundline.md`, `/descent.md`, `/auth.md`, `/checking.md`, `/privacy.md`, `/llms.txt`, `/llms-full.txt`, `/facts.json`, `/cryptography.json`, `/openapi.json` and `/release.json`
  - `/.well-known/*`, except `/.well-known/acme-challenge/*`: more signed documents, our contact file, and small files for browsers and agents
  - lists and signatures: `/manifest.json`, `/assets.json`, `/signature.json`, `/anchor.json`, `/hybrid-test-vector.json` and `/instruments/{id}`
  - services for software agents: `POST /mcp`, `POST /a2a` and the search at `/.well-known/search`
  - small files and redirects: `/robots.txt`, `/sitemap.xml`, `/security.txt`, `/favicon.ico`, `/og-card.png`, `/poppy.json`, `/mcp/server-card` and `/mcp/server-card.json`
  - the Sounding and Descent challenges, the chart at `/descent.json`, and the public log at `/soundings.json`

Everything else is outside this program, and this page doesn't authorize testing of it:

- any other subdomain of `candlefish.ai`, including `fonts.candlefish.ai`
- any address on `candlefish.ai` that isn't listed above, including `/api/meetings/webhook*` and `/.well-known/acme-challenge/*`
- systems run by other companies, including our vendors (such as Cloudflare, HackerOne, and external transparency logs)

If you aren't sure whether something is ours to authorize, ask us at the address above before you test it.

## What we promise

We consider security research done in good faith to be authorized, and we will not bring legal action against you or report you for it, including for bypassing technological measures we use to protect the systems in scope. We waive any restriction in our own terms of service or acceptable use policies that conflicts with the standard for good faith security research outlined here. If someone else brings legal action against you for research done within this policy, we will take steps to make it known that you acted in good faith. This applies to research done while this program is active. We cannot authorize testing of systems we do not own or host, and a third party is not bound by this promise.

By good faith we mean testing, investigation or correction of a security flaw carried out to avoid harm to people and used mainly to make the affected systems safer. Research done to extort, or that ignores this policy, is not covered.

We will credit you if you want credit and you are first to report a valid issue.

## What we ask of you

- Stop and tell us if you're unsure what your testing might do to a system. If you think you caused damage, report what you have and ask before you go further.
- Don't read, change or destroy other people's data. If you come across personal data or confidential information that isn't yours, stop testing, don't keep or share it, delete any copy you hold, and tell us the type of information, without attaching the data itself.
- Don't move, attempt to move, or connect to any money, bank account or other financial account.
- Don't buy, ask for, or use anyone else's login credentials. Don't use a vulnerability to threaten us or demand anything.
- No denial of service. Don't flood our systems, the public Sounding log or its daily limits. If you think a limit isn't enforced, send us your reasoning and a few requests, not thousands.
- Don't try to trick anyone, by phishing or by opening support requests, and don't attack offices or equipment.
- You're responsible for the accuracy of anything you send us, including anything written or tested with an AI tool.
- Run automated tools only while a person is supervising them, in real time.

## Research done with AI agents

Research done with AI agents is welcome here. It is covered by the promise above on the same terms as any other research, and we ask four things of it.

1. A person supervises the agents while they run, and checks every finding before it reaches us.
2. The agents keep to about 5 requests a second to any one host and 2 connections at a time. When a system answers 429 or a 5xx error, they back off and pause before they try again.
3. Before a report reaches us, a person has run its steps or its proof of concept and seen them work. We will close output from a scanner or a model that nobody has verified.
4. Live credentials and other people's data stay out of your models.

If your agents come across personal data or confidential information that isn't yours, the rule above applies in full: stop testing, don't keep or share it, delete any copy you hold, and tell us the type of information, without attaching the data itself.

Our own agents work to these limits when we test another company's systems, unless that company sets its own.

## What to expect, and when

We aim to acknowledge your report within 48 hours, to tell you within five business days whether we accept it, and to close it, fixed or explained, within thirty business days. We'll keep you informed until then. These are aims, not guarantees. Business days count Monday to Friday including holidays, the way HackerOne counts them.

If you plan to publish what you found, say so at the start of your report, and we'll agree the timing with you. After 90 days we won't ask you to wait any longer.

We don't pay rewards. Reports that only describe missing hardening with no demonstrated impact are, in HackerOne's words, "closed as invalid except in rare circumstances demonstrating clear security impact". We use HackerOne's standard list of ineligible findings for this.

## How the site protects itself, and how you can check

The pages on `candlefish.ai` run only our own scripts. The files they're made of, apart from the typefaces, are on a list of fingerprints at [candlefish.ai/assets.json](https://candlefish.ai/assets.json). Our server signs that list about once a minute in two ways: with Ed25519, which a lot of software uses today, and with ML-DSA-65, which is designed to hold up against a quantum computer. Our documents are on a second list, [candlefish.ai/manifest.json](https://candlefish.ai/manifest.json), signed the same two ways with keys the server doesn't have. One of the documents, [candlefish.ai/release.json](https://candlefish.ai/release.json), holds the fingerprint of the first list, so those keys cover the pages too.

The keys' fingerprints are also in our DNS, at `_candlefish-keys.candlefish.ai`, signed with DNSSEC. After each release, and once a day, we submit the signed heads of the document list and the public log to Sigstore Rekor, a public record that we don't run.

[candlefish.ai/checking.md](https://candlefish.ai/checking.md) shows how to check the pages with curl, jq and OpenSSL, in about five minutes. [candlefish.ai/cryptography.json](https://candlefish.ai/cryptography.json) lists the cryptography the site's code uses, apart from the small ciphers in the challenges, which are made to be solved.

A good check shows that nobody changed a page on its way to you. It doesn't show that nobody has broken into the account our server runs in, which holds the server's own keys and our DNS.

## About this program

This program is run by Candlefish, Inc. HackerOne describes the program there as open scope with its safe harbor; what we can authorize is what this page says.

If the program ends, this page will say so, and the promises above stop for research done after that date. This page may change. The version in force when you report is the one we will honor.

---

Version of December 24, 2026. Our contact file is at [candlefish.ai/.well-known/security.txt](https://candlefish.ai/.well-known/security.txt). A separate contact file, at [highline.work/.well-known/security.txt](https://highline.work/.well-known/security.txt), also links here, and that adds nothing to the list above. Candlefish, Inc. is affiliated under common leadership with Candlefish.ai LLC (d/b/a Highline, Colorado Secretary of State ID 20251819355). Our public code is at [github.com/candlefish-inc](https://github.com/candlefish-inc) and [github.com/aspenas](https://github.com/aspenas).

This organization default file mirrors our authoritative published policy at [https://security.candlefish.ai/](https://security.candlefish.ai/) (also at [https://security.candlefish.ai/policy.md](https://security.candlefish.ai/policy.md)); the version in force at [https://security.candlefish.ai/](https://security.candlefish.ai/) when you report is the one we will honor.
