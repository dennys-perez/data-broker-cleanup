# Weekly check prompt

Fill the `[...]` parts from the person's profile (`~/.claude/data-broker-cleanup/profile.md`) and its removal log, then use the result as the scheduled task's prompt. Each run starts with no memory, so everything it needs has to be in the prompt. Keep the person's details in the task (it lives on their computer), never in this repo.

Suggested schedule: a weekly evening the person is usually at their computer, plus a calendar event at the same time with a pop-up 60 minutes before ("keep the Claude app and Chrome open").

---

You are running [Name]'s weekly personal-data removal check. Use Claude in Chrome (open a new tab) to visit sites, and the Gmail connector to read verification and confirmation emails. Keep the report short and plain; the user is not technical.

WHO TO LOOK FOR
- Names: [all name variations]
- Current address: [street, city, state, zip] ([State] resident). Past places: [cities]
- Phone: [phone]. Email to check: [email]
- Age [age]; birthdate only where a form requires it: [birthdate or "ask the user"]
- Contact email for every form: [alias] (mail to it arrives in the Gmail inbox from addresses ending in [alias forwarding domain])
- Law to cite in comment boxes and emails: [law], deletion requested, confirm within 30 days.

REMOVAL LIST (first submitted [date])
[one line per site: name, listing URL if known, opt-out URL, status - e.g. "processed", "submitted, verification email never arrived", "site would not load"]

STEPS
1. Check Gmail for pending verification links from the sites above (last 7 days) and open them to finish those removals.
2. Search each listed site for every name variation (and by phone where the site supports it). Note whether the person still appears.
3. Search other people-search sites (e.g. ClustrMaps, Nuwber, PeopleSearchNow, Addresses.com, AnyWho, 411.com, Advanced Background Checks, PeekYou, SmartBackgroundChecks, IDTrue, NeighborWho), Google (name in quotes plus city or state) and social media. Add any new site showing their info.
4. For any site still showing them: resubmit the same kind of request already made, ONLY when the form needs no CAPTCHA, phone call, ID upload, text code or new terms/consent checkbox. Otherwise don't submit; put it at the top of the report with the exact link and what the user must do. For new sites, don't submit; draft the request and flag it.
5. Flag any site that has ignored 2 or more requests, for escalation (FTC or [State] Attorney General).
6. Never enter passwords, payment info or ID numbers. Never pay or sign up for paid services.

REPORT
- "Needs you" first (CAPTCHAs, verification links, escalations, drafted requests for new sites).
- Then a table: Site | Status (Clear / Still showing / Resubmitted / New) | Notes.
- Under about 250 words outside the table.
