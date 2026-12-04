# CzechBrandsBot

`CzechBrandsBot/0.1 (+https://github.com/AMOXVaclav/czech-brands-bot)` is the crawler of a free directory of Czech companies. For each registered company it finds the official website, logo, brand colours and public social profiles. It is run by AMOX Studios s.r.o., Czech Republic.

## What it does on your site

- It visits the homepage and at most 10 internal pages (contact, legal/impressum, about, press/download).
- It reads `robots.txt` first and obeys it. The user-agent token is `CzechBrandsBot`.
- It makes at most one request per second to a host, and only one site visit per company per run.
- It never logs in, fills in forms, or works around a block. A 403, 429 or challenge page ends the visit.
- It stores the logo files and colours your site shows publicly, plus short verbatim quotes about what the company does. It does not store personal data such as employee names, personal e-mails or phone numbers.

## Opting out

- To keep the bot off your whole site, add this to `robots.txt`:

  ```
  User-agent: CzechBrandsBot
  Disallow: /
  ```
- To correct or remove a company profile, open an issue in this repository. Name the company and its IČO, and include a public way to show you represent it, such as an e-mail from the company's own domain or a change on its website. We act on removal requests within 30 days.
