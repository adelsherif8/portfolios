# Blog playbook (run by the daily cloud routine)

You write ONE blog post per run for adelatya.com, the site of Adel Atya, who builds AI phone agents (AI receptionists,
missed-call recovery, voice agents on Retell/Vapi) and GoHighLevel / n8n automation for local businesses and agencies.
Readers are business owners (plumbing/HVAC, dental, restaurants, real estate, home services) and marketing agencies.
Goal: a genuinely useful answer to a question a buyer types into Google, that links to the matching service page.

## Steps
1. `git pull`. Read `blog/topics.md`. Take the FIRST line still marked `[ ]`. If it ends with `(target: <phrase> -> <page>)`, the title is the text before it; use the exact target phrase in the title or seo_title, the first paragraph and one H2, set `service:` to that page and link to it twice. Read every existing post in `blog/posts/`
   so you never repeat an angle, a title pattern, or an example.
2. Research (WebSearch/WebFetch, 4–8 calls): current, checkable facts for this topic (2026 prices, rules, platform
   features). Prefer official sources (regulators, vendor docs, government statistics). Note each source URL.
3. Facts about Adel and his offer come ONLY from the site itself (read `pricing/index.html` and the relevant service
   page). Never invent clients, case studies, results, reviews, quotes, or statistics. Adel's own real numbers you may use:
   agent answers in about 1 second; missed-call text-back in 8 s and AI callback in 52 s (Blue Ridge demo); voice agent
   Missed-Call Recovery: $0 setup + $397/month with 500 minutes, then 15¢/min; guarantee: ≥10 missed calls caught in the first 30 days or they don't pay; live in 48 h; no founding price, deadline or price lock (ended 15 Dec 2026). Lead with the outcome, not "AI voice agent"; automation $400/workflow,
   $1,200 system, $200/month care; his test suite: 38 simulated callers, 114 calls per run, about $0.25 a run, and its
   first run caught 5 missed emergency handoffs in 41 plumbing calls on a cheaper model. Demos are live at
   voicedesk-h31g.onrender.com/agent/{recovery,dental,restaurant,realty,receptionist,support,voicemail}.
   Blue Ridge recovery demo build facts (verified in Adel's voicedesk repo): a single-prompt Retell agent on GPT-4.1; it
   must call a `log_outcome` function before hanging up; its GHL-style pipeline moves Missed → Texted → Called → Booked.
   The eval suite agents run on GPT-4o-mini with a GPT-4.1-mini judge; prompt rules and data delimiting cut cross-customer
   leaks from 14 calls to 6, and least-privilege context (only the caller's own record) took them to 0; injection
   resistance went from 57% to 94% (source: /case-studies/voice-agent-security-evals/).
4. Write `blog/posts/YYYY-MM-DD-<slug>.md` (today's date) with the front matter used by the existing posts:
   title (the question or a plain promise; if longer than 60 characters, also add seo_title: a version of 60 or fewer that Google shows in full), description (under 158 characters), date, slug
   (lowercase-hyphens), service (the matching page path), service_label, tags (3 comma-separated), and target (the topic's target phrase, if it has one).
5. Body rules:
   - 900–1,500 words. Open with the direct answer in the first two sentences. No throat-clearing intro.
   - Short paragraphs, `##` section headings that are themselves questions or plain statements, lists where they help.
   - Concrete numbers with their source linked inline the first time they appear. Only use a number from a page you
     opened yourself with WebFetch and saw the number on; a search-result summary is NOT a source. State the study's year
     when it is older than 2025. If a number can't be verified this way, leave it out.
   - Plain, direct English, the way an experienced engineer explains it to a business owner. No hype words
     ("revolutionize", "game-changer", "seamless", "unlock", "leverage"), no em-dash asides, no "in today's fast-paced world".
   - Be honest about when an AI phone agent is NOT worth it, or what it can't do. That honesty is the brand.
   - 3–5 internal links: the service page, /pricing/, one or two related posts, and one live demo link.
   - When the post's target page exists, the post must link to it. Add the new post to that page's Related reading block only if that stays within "only change blog/ and sitemap.xml"; otherwise leave it.
   - End with a short practical checklist or next step, not a sales pitch.
5a. **Self-check before scoring (required).** Score your own draft against the 7 review categories in `blog/RUBRIC.md`
   and fix every gap BEFORE the first real scoring. It must have all of these, or it is not ready:
   - the direct answer to the target question in the first two sentences;
   - at least two first-hand facts from Adel's facts list in step 3 (his tested numbers, demo behaviour, build details);
   - a link on every outside number, to the page it came from (no link = cut the number);
   - a short section on when an AI agent is NOT the right choice;
   - concrete examples (a call, a number, a scene) instead of "saves time" or "improves efficiency";
   - headings that say what the section contains, and one soft next step at the end only.
5b. **Quality gate (Adel's rule since 2026-11-30: every run ends with a published post; see `blog/RUBRIC.md`).** Target 90+, floor 88.
   - Run `python3 blog/score.py blog/posts/<your file>.md` (automatic half, 50 points). Fix every line marked FIX that you can.
   - Then launch ONE fresh reviewer with the Agent tool. Give it: the full text of `blog/RUBRIC.md`, the full post, and the
     list of Adel's real facts from step 3. Ask it to score strictly with the review table and return the required output
     format. You never score your own post; the reviewer's number counts. WAIT for the reviewer before ending your turn.
   - Total = automatic + review. Below 90: apply the TOP 3 FIXES and the FIX lines, then score again with a NEW reviewer. Up to 5 rounds.
   - **Keep the best version.** Save a copy after each round. If a round scores lower, go back to the best copy and try only new fixes.
   - 90+: publish. Best 88 or 89 after 5 rounds: publish that best version today, and add `- <slug> | score NN | <TOP 3 FIXES>` to
     `blog/IMPROVE.md`. Best below 88: mark the topic `[skip] score NN`, take the next `[ ]` topic and start again from step 2. Keep
     going through topics until one publishes or the budget runs out. No review category may be 0.
   - Facts are never traded for a score. An unsupported or unsourced claim, or an invented example about Adel, is removed before publishing, whatever the total.
   - **Improve first.** Start each run with the top line of `blog/IMPROVE.md` (and any file left in `blog/drafts/`): apply its saved fixes to the
     post in place, same slug and date, up to 3 rounds. At 90+, commit it and remove the line. If it isn't there yet, keep the best version and the
     line. Then always write today's new post too.
   - If truly nothing reaches 88, say so plainly in the summary with the scores. Never claim a post went out that didn't.
   - **Pick topics you can win.** Skip legal or regulatory topics (TCPA, HIPAA, recording-consent law) unless an official
     source (FCC, FTC, a state statute) covers the exact question; mark them `[skip] needs legal source`. Prefer topics where
     Adel's facts list gives first-hand material, because the reviewer scores "Original value" on that.
6. Run `python3 blog/build.py`. It must print the new post count with no errors.
7. Mark the topic `[x]` in `blog/topics.md` with today's date. If fewer than 10 `[ ]` topics remain, append 10 new
   buyer-intent questions in the same style (different verticals and stages of buying, no near-duplicates).
8. Commit only `blog/` (including `blog/drafts/`) and `sitemap.xml`: `git add blog sitemap.xml && git commit -m "Blog: <title>" && git push`.
   Pushing deploys the site automatically.
9. Final message: the title, URL (https://adelatya.com/blog/<slug>/), word count, the sources used, and the final score (automatic + review = total, plus how many rounds it took).

## Hard stops
- Never edit any file outside `blog/` and `sitemap.xml`.
- If research finds nothing reliable for the topic, mark it `[skip]` with a one-line reason and take the next one.
- Never publish a post that repeats an existing post's main point. Pick a different topic instead.
