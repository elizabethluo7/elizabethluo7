# Scout · A local job search and application tracker

**Personal project · AI-assisted development · Python, SQLite, JavaScript and Chrome**

I wanted to spend less time reviewing duplicate postings and more time comparing roles. I used AI coding assistance to build a local dashboard that gathers listings, checks eligibility requirements and ranks jobs by fit and recency.

## Decisions I made while using it

- A posting’s age affects its rank. A strong older match can still surface.
- A résumé draft draws from project-specific evidence. I can inspect the source, edit a bullet or swap a project before exporting.
- If a site parses a résumé incorrectly, the browser extension lets me review proposed changes before replacing existing entries.

## Testing

I used simulated forms and browser tests to check how the extension handled repeated work-history entries, dates and fields that already had values. One recurring problem was that a field could move after another answer changed the form. The extension checks the field again before filling it.

This overview omits application records, personal configuration and account data.

[Back to portfolio](https://github.com/elizabethluo7)
