# Centre for Law in Action website

Static HTML, CSS and JavaScript. No npm install, paid API, build step or database required. Designed for a public GitHub Pages institutional research site. Not a commercial SaaS deployment.

## Preview locally
From this folder run `python3 -m http.server 8000` and visit http://localhost:8000. Opening HTML directly with file:// will not load JSON data.

## Publish
1. Upload the CONTENTS of this folder, not the enclosing folder, to the repository root. Keep existing files safe; review changes before committing. Include `.nojekyll` and `CNAME`.
2. Repository owner: Settings > Pages > Deploy from a branch > main / (root). Save. Use the actual default branch if it differs.
3. Owner: verify cla.org.in in GitHub account Settings > Pages using the TXT value GitHub provides. Configure custom domain in repository Settings > Pages as cla.org.in.
4. Hostinger DNS zone: replace conflicting parking A/AAAA records for @ and conflicting www website records only. Add A @ 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 as four records; CNAME www nidhilaw01.github.io. Preserve MX/TXT and other unrelated records. No wildcard DNS. Enable Enforce HTTPS after successful DNS check.
5. Review every page, check both domain variants and test downloads on mobile.

## Publish a report (owner or collaborator)
- Use GitHub web UI > Add file > Upload files in reports/ to upload the approved PDF. Example filename: climate-report-2027.pdf. Do not upload confidential drafts, participant data or personal identifiers to a public repo.
- Edit data/publications.json using the pencil icon. Add an object to the JSON array; use a comma between entries, never after the final entry. Example (replace all sample metadata):
```json
[{"title":"Approved report title","series":"Reports","author":"Author name","date":"2027-02-28","description":"Public abstract","file":"reports/climate-report-2027.pdf"}]
```
- Commit changes. The Insights library automatically displays the new entry and links to the file. It supports searching and filtering by publication series. For externally hosted publications replace `file` with `url`.

## Add an award or collaboration
- Upload approved photographs to awards-media/ (with permission from people pictured).
- Edit data/awards.json; preserve existing entries. Example object (not a claim of an actual award):
```json
{"title":"Approved award title","type":"Award","date":"2027-01-01","description":"Verified description","people":["Participant name"],"image":"awards-media/event.jpg","imageAlt":"Description of photograph","url":"https://example.org"}
```
- Commit. The gallery renders photographs, participant names, dates, descriptions and source links. No public upload form or insecure credentials. To enable a nontechnical dashboard later, use an authenticated CMS with a server-side OAuth flow; GitHub Pages cannot accept uploads on its own.

## Before public launch
- Confirm founder bio and obtain approved photo, official email, social handles, address, legal registration wording. Contact and newsletter intentionally do not collect data yet. Connect approved form/newsletter service later and review privacy terms before activating.
- Confirm British Council wording/logo usage. No British Council logo used. Confirm team consent before adding additional people; awards currently contain grant selection only. Do not publish internal grant documents or pitch drafts.
- Upload real reports and approved essays. Planned pieces are marked as in preparation.
- Review legal information, privacy and terms. Tracker contains four research-scope records with authority homepage links, not clause-level source citations or current compliance rules. Legal review, exact document links, obligations, dates and real-world testing still required. Search, filters and downloadable research notes do not establish validated TRL or competition eligibility.
- No donation/payment functionality. GitHub Pages prohibits primarily commercial SaaS; host a future paid product separately.
