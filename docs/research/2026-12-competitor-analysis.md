# Competitor analysis and strategy review — December 2026

Research date: 2026-12-10. Follows on from
[2026-11-market-research.md](2026-11-market-research.md). Ahrefs data is dated
2026-12-09. Competitor feature claims come from the vendors' own pages and have
not been tested.

## 1. Summary

- **Our wedge against Groups.io and Gaggle is price.** Both charge per member.
  MailMouse plans one flat price per group.
- **GDPR and archives do not set us apart.** Both rivals publish GDPR material
  and both have a searchable archive. Our only real privacy edge is **EU
  hosting** (Gaggle is UK-hosted, Groups.io is US-hosted).
- **"Lands in the inbox" and "outlives the organiser" are aimed at Google
  Groups.** We have not checked how Gaggle or Groups.io handle these, and
  Groups.io already lets a list have more than one owner. Do not claim them as
  advantages over these two rivals until someone checks.
- **SEO gaps exist.** Neither rival targets churches, clubs or "my email goes
  to spam" searches. Gaggle depends on a single Gmail how-to page.
- **Verdict:** worth pursuing as a small, profitable, slow-growing business,
  not a venture-scale one. Pre-sell before building much more.

## 2. Wedge against Groups.io and Gaggle

| Point | Strength | Notes |
|---|---|---|
| Flat price per group, never per member | Strong (main wedge) | Groups.io ≈ $0.04/member Premium, $0.10–0.20 Enterprise. Gaggle $0.10–0.20/member, $10–20/mo minimum. |
| Simpler than Groups.io | Medium | Groups.io has a calendar, wiki, polls and photos. Does not apply to Gaggle, which is also simple. |
| EU-hosted | Medium, mostly for EU customers | Gaggle: UK. Groups.io: US. |
| GDPR compliant | **None** | Both rivals publish GDPR pages and DPAs (data processing agreements). |
| Searchable archive | **None** | Both rivals have one. |
| Inbox delivery, handover | Unverified against these two | Aimed at Google Groups. |

### GDPR

- **Gaggle** (Seven Forty Six Ltd, England): has a GDPR statement (v1.0,
  effective 2026-09-01) and a DPA covering UK/EU GDPR. A product page also
  lists SOC 2 Type 1 (a security audit report), SSO (single sign-on) and MFA
  (two-step login).
- **Groups.io** (US): has a "GDPR Compliance" page, a DPA and a privacy policy.
  It moves EU data abroad under Standard Contractual Clauses (EU-approved
  contract terms). It does not make GDPR a selling point.

The README's older claim that Groups.io "doesn't specifically highlight GDPR
compliance" is out of date.

### Archive

- **Gaggle:** every message is archived and searchable, with attachments.
  Admins choose whether members can see the archive.
- **Groups.io:** full web archive with search. The owner sets it public or
  private. Members can download it as mbox (a standard email archive file) if
  the owner allows this.

## 3. SEO analysis (Ahrefs, 2026-12-09)

| | Gaggle | Groups.io | MailMouse |
|---|---|---|---|
| DR (domain strength, 0–100) | 61 | 84 | 9 |
| Visits/month from Google (worldwide) | ~5,000 | ~18,800 | — |
| Keywords it ranks for | 1,370 | 11,826 | — |
| Paid keywords | 32 | 0 | — |

### Gaggle

- About 46% of its traffic comes from one page:
  `/how-to-create-group-email-gmail` (~2,300 visits/month, 803 keywords). Only
  2 sites link to it, so it is beatable. We have a matching page.
- The rest comes from definition pages: what is a mailing list (~350), what is
  a listserv (~180), send without showing recipients (~180), Outlook
  distribution list (~100).
- Industry pages are weak. Non-profit and HOA (homeowners' association) pages
  get about 5 visits each and rank #8–9.
- Ranks for no church, school, club, PTA, alumni or spam keywords in the US.
- Runs comparison pages for every rival (`/groups-io-alternative`,
  `/google-groups-alternative`, `/mailman-alternative`, `/listserv-alternative`).
  These get little traffic.

### Groups.io

- Almost all traffic goes to public group archives (recipes, trivia, hobby
  threads). That traffic is not from people shopping for a mailing list.
- Its sales pages (`/static/pricing`, `/static/compare`, `/static/welcome`)
  only rank for its own brand name, at about 50 visits each.
- In practice it does not compete for searches where someone is shopping for a
  group email tool.

### Gaps (US monthly volume)

| Keyword | Volume | KD | Gaggle | MailMouse page |
|---|---|---|---|---|
| why are my emails going to spam | 700 | 10 | not ranking | `why-group-emails-go-to-spam` (narrower angle) |
| church mailing list | 200 | 0 | not ranking | `church-email-list` |
| church email list | 100 | 0 | not ranking | `church-email-list` |
| church email | 100 | 1 | not ranking | `church-email-list` |
| hoa email + hoa email communication | 150 | 0 | #8–9 | `hoa-residents-associations` |
| shared email address | 90 | 1 | not ranking | none |
| google groups spam | 50 | 0 | not ranking | none |
| neighborhood email list | 40 | — | not ranking | none |
| google groups alternative(s) | ~250 | 0 | #4–5 | `google-groups-alternative` |

Groups.io's sales pages do not rank for any of these. Its group archives were
not checked keyword by keyword.

Caveats: the volumes are small (tens to hundreds of visits each). With DR 9,
even easy keywords may take months to rank.

## 4. Is the product worth pursuing?

Founder's assumptions: (1) email is unsexy, (2) the product is AI-proof.

**"Email is unsexy" — true, and it helps.** Few new entrants arrive. The
existing rivals are small. Lists are sticky: moving means telling every member
about a new address.

**"AI-proof" — half true.**
- The *need* is AI-proof. A group still needs one address that reaches
  everyone.
- The *business* is not:
  1. AI coding tools make a basic mailing list cheap to copy. Protection has
     to come from inbox delivery, trust and brand, not code.
  2. Google's AI answers reduce clicks on "how to" pages. That is Gaggle's main
     source of customers and the core of our content plan.

**Against:**
- Search volumes are small.
- Volunteer groups pay little. At €5/list, 1,000 paying lists ≈ €60k/year.
- Running delivery for many groups is hard. One spammer can damage delivery
  for every customer, so abuse checks are ongoing work.

**Decision:** pursue as a calm, slow-growing side business. Pre-sell first.
Proposed test: **20 groups paying or committed to pay within about 3 months.**
If we can't reach that, stop.

## 5. Adjacent ideas (ranked)

The November research had feature ideas only. These are adjacent products.

1. **Free "why is my email going to spam?" checker.** Checks a domain's
   SPF/DKIM/DMARC (the records that prove who sent an email) and explains the
   result in plain English. Targets "why are my emails going to spam" (700/mo,
   KD 10, no rival ranks). An AI answer can't check the user's own domain, so a
   tool like this keeps getting clicks. Brings people to MailMouse, and could
   later become paid monitoring.
2. **Role addresses for clubs and tiny businesses** (`secretary@ourclub`,
   `bookings@shop`). The address stays the same when the person changes.
   "shared email address" is 90/mo at KD 1, untargeted. ImprovMX is close but
   aimed at developers.
3. **Club membership with dues.** Yearly payment via Stripe; the list removes
   members who stop paying. Raises how much each group pays. Risk: club
   membership software is crowded.
4. **Short-lived event lists** (weddings, trips, funerals). Every guest sees
   the brand. Each list earns little and does not renew, so better as a
   feature that brings in users than as a business of its own.

Not recommended as separate products: AI digest, "ask the archive". They are
good features, but any rival can add them quickly.

## 6. Sources

- Groups.io GDPR: https://groups.io/static/compliance
- Groups.io privacy policy: https://groups.io/static/privacy
- Groups.io archive search: https://groups.io/helpcenter/manual/membersmanual/topicsmsgs/msgs_searchingfor.htm
- Groups.io archive download: https://groups.io/helpcenter/manual/membersmanual/topicsmsgs/msg_archive_downloading.htm
- Gaggle GDPR statement: https://gaggle.email/gdpr-statement
- Gaggle DPA: https://gaggle.email/dpa
- Gaggle security: https://help.gaggle.email/article/265-information-security-data-privacy
- Gaggle message archive: https://gaggle.email/message-archive
- Gaggle archive admin guide: https://help.gaggle.email/article/44-message-archive
- Ahrefs Site Explorer and Keywords Explorer, 2026-12-09
