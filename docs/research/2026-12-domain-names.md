# Domain name shortlist — 2026-12-10

## Why

mailmouse.com is for sale at about USD 10,000. That is too expensive. We
want an affordable `.com` that fits the brand: an animal mascot and
volunteer-run groups (see [2026-11-market-research.md](2026-11-market-research.md)).

## Top 10

All ten were free on 2026-12-10. Each name passed two checks (see "Method").

| # | Domain | Why it fits |
|---|---|---|
| 1 | **groupmouse.com** | Says "group" directly. Keeps the mouse. Closest to the current brand. |
| 2 | **villageletter.com** | Sounds like a local newsletter. Fits churches, clubs and residents' associations. A mouse logo still works. |
| 3 | **harbormouse.com** | A harbour is a safe place where things arrive. Keeps the mouse. |
| 4 | **mouseletter.com** | A play on "newsletter". Keeps the mouse. |
| 5 | **squeakletter.com** | Playful. A mouse sound plus a mail word. |
| 6 | **plummouse.com** | Short. The color gives a ready-made brand color. |
| 7 | **clubsqueak.com** | Says "club", one of our core audiences. Playful. |
| 8 | **burrowpost.com** | A mouse home plus a mail word. |
| 9 | **tealletter.com** | Short and calm. The color gives a brand color. No animal. |
| 10 | **squeakpost.com** | Short and easy to say. |

## Method

1. We generated name combinations from short word lists: animals, insects,
   animal homes, village places, colors, ocean words and cities. Each
   word has one or two syllables. We combined them with mail words (post,
   letter, note, news) and group words (club, crew, group, village). The
   approach follows the `caspii/domainfinder` script (front word + back word).
2. `dig` asked the `.com` registry about each name. The answer `NXDOMAIN`
   means the registry has no DNS (name server) record for the name.
3. `whois -h whois.verisign-grs.com` confirmed the shortlist. The answer
   "No match" means nobody owns the name.

Step 3 matters. `dig` reported mailotter.com, bumblepost.com and
mailmeadow.com as free, but `whois` showed that all three have owners.

About 6,300 combinations were generated and about 3,200 passed `dig`. 87
names passed both checks.

## Before buying

- Confirm the price at a registrar (a shop that sells domain names). Some
  unregistered names have a premium price, and `dig` and `whois` do not
  show it.
- Availability changes. Re-check the name on the day you buy.

## Rejected, already registered

mousemail, mousepost, sendmouse, mailwren, mailbee, inboxowl, mailbadger,
mailhedgehog, mailotter, bumblepost, mailmeadow, ivorymouse, jadeletter,
azurepost.
