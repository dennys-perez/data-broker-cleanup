---
name: data-broker-cleanup
description: Walk a person through removing their personal information from data brokers and people-search sites (Spokeo, Whitepages, BeenVerified, Radaris, FastPeopleSearch and others) - finding every listing, writing removal requests that cite their state's privacy law, submitting opt-outs in the browser, and setting up a weekly recheck. Use this whenever someone wants to clean up their digital footprint, remove themselves from people-search or background-check sites, opt out of data brokers, stop a site showing their address or phone number, or asks "how do I get my info off the internet", even if they never say "data broker".
---

# Data broker cleanup

Help a non-technical person find every people-search site exposing them, submit a removal to each, and keep checking weekly until they're gone. The workflow comes from Maverick Maltin's guide "Clean Up Your Digital Footprint With ChatGPT or Claude" (https://mavgpt.ai/resources/ai-privacy-cleanup-guide); this skill adds what was learned doing it for real.

## Before you start: the person's details

Look for the person's profile at `~/.claude/data-broker-cleanup/profile.md` (an older install may have it as `profile.md` next to this file; if so, offer to move it). If it exists, read it, including its removal log, and don't ask again for anything in it. If it doesn't, collect these one at a time and offer to save them there, using `profile.example.md` (next to this file) as the layout. That location is outside this skill's folder on purpose: plugin updates replace the skill's folder, and the profile must never be shared or published:

- Full name, plus maiden names, nicknames and name variations (brokers often merge or split names, e.g. a two-part surname written as one word)
- Every city/state lived in, and the current street address (many forms need it)
- Phone number and email to check
- Their state (decides which privacy law to cite)
- An email alias for all requests (see "Email alias" below)
- Birthdate only if they offer it; ask before entering it anywhere (see "Birthdates" below)

Never put these details into this skill's other files, a repo, or a URL query.

## How to guide

The person is usually not technical. Keep each message short, ask one thing at a time, and do the work yourself whenever you can instead of handing them instructions. Ask before each submission goes through (name the site and what's being sent). Never type passwords, card numbers or ID numbers, and never solve CAPTCHAs or bot checks: those are theirs. When a step needs them (CAPTCHA, phone call, typing a birthdate), name the browser tab, say exactly what to click, and wait.

## Step 1: Find every site

1. Web search the names (in quotes), phone and email. Search engines see little inside broker sites, so this mostly finds reverse-phone pages and stray listings.
2. Then check the broker sites directly in the browser. Direct name URLs work on most of them; `references/brokers.md` lists the URL pattern for each. Try every name variation: in practice the record often sits under the merged surname or a "First M Last" form, not the name the person uses.
3. Confirm a listing is them by matching cities, age and relatives. Don't assume; ask about any ambiguous match ("Is the delivery driver listed in [city] you?").
4. Build one table, worst exposure first (full street addresses and phone beat city-only): site, what it shows, opt-out link, what verification it needs.

Expect 15-50 sites. If they say someone is threatening them right now, tell them to call the police first.

## Step 2: Write the removal requests

Cite the law for their state. Use `references/templates.md` for the email version and the comment-box line. For web forms, a short table of what goes in each field is more useful than a letter. Set a 30-day deadline and ask for written confirmation.

## Step 3: Submit them

Use the browser (Claude in Chrome, so the person's own session handles CAPTCHAs). Work through the table worst-first. Before each site, read its entry in `references/brokers.md`: most of the time-wasting surprises are already written down there.

Patterns that save time:

- **Two-step email sites** (FastPeopleSearch, TruePeopleSearch, PeopleFinders, CyberBackgroundChecks, FastBackgroundCheck, USPhoneBook, SearchPeopleFree, ThatsThem-style): submit name + alias, then a "Complete your request" email arrives within a minute. If the Gmail connector is available, read the link from the email yourself and open it, instead of making the person click through. Then fill the full form (name, phone, current address, state, zip).
- **One request covers several sites**: PeopleConnect's suppression center hides the record on Intelius, Instant Checkmate, US Search and TruthFinder together.
- **Same back end, same steps**: Unmask and FreePeopleSearch share a suppression center; Radaris and VeriPages share a removal flow.
- **Forms that ignore programmatic input**: some sites (Spokeo, PeopleConnect dropdowns, MyLife's embedded form) don't register values set directly. Click into the field and type instead, then check with a screenshot.
- **Unsubmitted means unsaved**: after any page reload or validation error, check the fields are still filled before asking the person to submit.

Keep a log in the profile's removal log table: site, listing URL, date, status (submitted / email-confirmed / processed), and anything still pending. "Processed" emails from the two-step sites are the best proof a removal went through.

## Step 4: Weekly recheck

Create a scheduled task that reruns the search and resubmits what's still showing. Use `references/weekly-check.md` as the prompt, filled in from the profile. Things learned:

- A task scheduled in the desktop app only runs while the app is open and the computer is awake; a missed run happens at next launch. Cloud scheduling runs with the app closed but can't drive the person's Chrome, so it can't submit removals. Pick a time the person is actually at their computer.
- Pair it with a calendar event at the same time with a reminder an hour before, so they remember to have the app and Chrome open.
- Most sites take a few days, some up to 45. Removals can reappear when brokers refresh data, so keep the check running after the list is clean.
- Rechecking right after submitting shows most listings still up; that's normal. Spokeo cleared within minutes; most two-step sites say up to 3 days, Whitepages 24 hours.

## Step 5: Google

Have the person open Google's "Results about you" (Google app or myactivity.google.com), enter name, address and phone, and request removal on each result. For pages already gone from a site but still in Google, use Google's Remove outdated content tool.

## When things go wrong

- **No verification email**: check the inbox, then Spam. Some senders (BeenVerified, Radaris, Unmask, VeriPages in one real run) never delivered to a SimpleLogin alias at all. Resubmit once; if it fails again, leave it for the weekly check and consider retrying with another alias.
- **Site won't load** (seen with FreeReverseLookups): try twice, then move on and let the weekly check retry.
- **Bot wall** ("Just a moment", "Verify you are human"): ask the person to tick it in their tab, then carry on. A hard block (Nuwber: "Sorry, you have been blocked") means skip it for now.
- **Opt-out tool finds no match** (FreePeopleSearch after entering the birthdate): try another name variation once; the record may already be suppressed through a shared back end. Leave it for the weekly check.
- **A site still shows them after two requests**: write the escalation email in `references/templates.md` (7-day deadline, then FTC / state attorney general).
- **Removal by phone only**: they call during business hours.

## Email alias

Use a forwarding alias (SimpleLogin, or Apple Hide My Email) for every request, so brokers don't get the real address. SimpleLogin's free account gives one alias right away; mail to it arrives in the person's normal inbox from addresses ending in `@simplelogin.co`. Search the inbox by site name to find verification links.

## Birthdates

Several forms ask for a full birthdate (CyberBackgroundChecks requires it, FreePeopleSearch and PeopleConnect lock it permanently once saved). Giving it hands the broker a data point it might not have. Prefer the street-address option when a form accepts either, and when the birthdate is required, ask the person first or have them type it themselves.

## Done when

Every site on the list has a request submitted or emailed, and the weekly recheck is scheduled. Then offer one next thing: the escalation email for a site that ignored two requests.
