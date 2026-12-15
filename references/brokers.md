# Broker notes

What each site needed in a real run (December 2026). Sites change their forms, so treat these as a head start and check the page. `First-Last` means the name with a hyphen, e.g. `Jane-Doe`.

## Contents
- Quick table
- Site-by-site notes
- Sites that couldn't be done

## Quick table

| Site | Search URL | Opt-out | Verification | Time |
|---|---|---|---|---|
| Spokeo | spokeo.com/First-Last ; phone: spokeo.com/NNN-NNN-NNNN | spokeo.com/optout | listing URL + email link + CAPTCHA | minutes |
| Whitepages | whitepages.com/name/First-Last | whitepages.com/suppression-requests | phone call with code | 24 h |
| FastPeopleSearch | fastpeoplesearch.com/name/first-last | fastpeoplesearch.com/removal | two-step email | 3 days |
| TruePeopleSearch | (search on site) | truepeoplesearch.com/removal | two-step email + hCaptcha | 3 days |
| PeopleFinders | (search on site) | peoplefinders.com/opt-out | two-step email | 3 days |
| CyberBackgroundChecks | cyberbackgroundchecks.com/people/first-last | cyberbackgroundchecks.com/removal | bot check + two-step email; birthdate required | 3 days |
| FastBackgroundCheck | fastbackgroundcheck.com/people/first-last | fastbackgroundcheck.com/opt-out | two-step email; CAPTCHA on second form | 3 days |
| USPhoneBook | usphonebook.com/first-last | usphonebook.com/opt-out | two-step email + reCAPTCHA both steps | 3 days |
| SearchPeopleFree | searchpeoplefree.com/find/first-last | searchpeoplefree.com/opt-out | two-step email | 72 h |
| PeopleConnect (Intelius, Instant Checkmate, US Search, TruthFinder) | (inside tool) | suppression.peopleconnect.us | email link (15-min expiry) + birthdate + code to an email/phone on the record | immediate |
| BeenVerified | (inside tool) | beenverified.com/app/optout/search | bot check + hCaptcha + email link | up to 16 business days |
| Radaris | radaris.com/p/First/Last/ | radaris.com/control-privacy | bot check + reCAPTCHA + email link | 30-60 min after confirm |
| VeriPages | veripages.com/name/First/Last/ | veripages.com/inner/removal-service | email link | ~1 h after confirm |
| Unmask | unmask.com/First-Last/ | unmask.com/opt-out/ | terms checkbox + email link | 5-7 days |
| FreePeopleSearch | freepeoplesearch.com/Last/First/ | freepeoplesearch.com/opt-out/ | terms checkbox + email link + permanent birthdate | |
| MyLife | (search on site) | mylife.com/privacyrequest | email code + reCAPTCHA | |
| ThatsThem | thatsthem.com/name/First-Last | thatsthem.com/optout | none beyond bot check | 72 h |

## Site-by-site notes

**Spokeo.** Opt-out needs the exact listing URL (`spokeo.com/First-Last/State/City/p...`), not the search page. Search every name variation; the record may only be under the merged surname. The reverse-phone page (`spokeo.com/NNN-NNN-NNNN`) shows the owner's current street and city, which is a quick way to confirm which listing is theirs. Fields ignore programmatic input; click and type. Decline non-essential cookies first. Confirmation email arrives within minutes; the listing was gone on recheck soon after.

**Whitepages.** The search page sits behind a terms pop-up; skip it and go straight to the suppression page, which takes a listing URL. Get listing URLs from the search page's "View [Name]'s cell phone"-style links (`/name/First-Middle-Last/City-ST/ID`). A second listing may only show a checkout link with `wpId=...`; the listing URL is `/name/First-M-Last/City-ST/<wpId>`. Each listing: Remove Me → reason "I just want to keep my information private" → comment box (cite the law) → the person enters their phone and takes an automated call with a code. One call per listing.

**Two-step email sites** (FastPeopleSearch, TruePeopleSearch, PeopleFinders, CyberBackgroundChecks, FastBackgroundCheck, USPhoneBook, SearchPeopleFree). Same vendor pattern. Step 1: "I am: subject of the request", first/last name, email, certification checkbox, bot check, submit. Step 2: the "Complete your ... Privacy Request" email has a one-time link (24 h); the form wants name, phone, birthdate OR street address, city, state, zip, plus a certify checkbox. Prefer street address over birthdate where allowed. CyberBackgroundChecks requires the birthdate and has a free-text state field limited to 2 letters (type the 2-letter code, e.g. `TX`). SearchPeopleFree's date field needs `YYYY-MM-DD` set directly; typing digits left it invalid. Each sends "In Progress" then "Processed" emails within minutes.

**PeopleConnect.** Enter alias, accept terms, open the email link within 15 minutes (the link is wrapped in a tracker; the real target is `suppression.peopleconnect.us/registration-token?token=...`). Birthdate is locked once saved. Add every name variation on the Legal Name page. Pick the matching record, then verify through an email or phone already on the record (masked like `jan***@gmail.com`); the code arrives at that address. Set Desired Behavior to Suppressed and Save; the dropdown needed a few seconds to register before the status read "suppressed".

**BeenVerified.** The opt-out search needs a human bot check before results show. Then a request form (type "Do Not Sell My Information", account "No", name, email, age, street address, city, state, zip), then pick the record, add phone numbers to opt out, certify, hCaptcha, Remove my Info. Verification email never arrived at a SimpleLogin alias in our run.

**Radaris.** Search under name variations; the person may only appear under part of a compound surname. Removal page: Next → paste profile URL in the URL box (pressing Enter resets the page; click Next instead) → Start Removing → email → reCAPTCHA → Submit. Gives a tracking ID; status check needs another reCAPTCHA. Confirmation email didn't arrive at a SimpleLogin alias.

**VeriPages.** Six-step flow: Next, Next, paste profile URL (`*.veripages.com/profile/~First-Last/ID`), skip the "Scan" upsell, name + email, Next. Status page said "being processed" with no email received.

**Unmask / FreePeopleSearch.** Same suppression center. Enter email, tick terms (the checkbox can lose its tick after scrolling; check before Continue). Unmask's verification email didn't arrive. FreePeopleSearch's did; its link asks for a permanent birthdate, then legal name, then showed "unable to find any results" even though the public page listed four full addresses; likely already suppressed via a shared back end.

**MyLife.** The form is embedded (Jotform), so page-reading tools see nothing; use screenshots and click by position. Fields: state, first/last, city, zip, email validator (Verify Email sends a long code to the alias), birth year (required), optional middle initial, alias name, profile URL, reCAPTCHA. Sends a copy of the form as confirmation.

**ThatsThem.** Name search is behind a bot check, but the opt-out form loads directly: full name, street, city, state, zip, email, phone. No email step.

## Sites that couldn't be done

- **FreeReverseLookups**: listed the phone number with a name and street; site never loaded in two tries. Retry weekly.
- **Nuwber**: hard Cloudflare block ("Sorry, you have been blocked"). Retry weekly, or the person opens it in their own browser.
- **ClustrMaps**: didn't load. Retry weekly.
