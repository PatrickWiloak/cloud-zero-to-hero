# TODO

Working task list for **cloud-zero-to-hero** (Cloud Zero to Hero, https://cloud.noblerworks.com/). Read this at the start of a work session and keep it current as work completes - check items off with a date, add follow-ups as they surface. Stale TODOs are worse than none. Security debt (if any) is tracked separately in `SECURITY-DEBT.md`.

---

## CCNA v2.0 (2027-01-01)

- [ ] 2027-02-03 (Pat OK first) v1.1 is over: remove `exams/cisco/ccna-200-301/notes/06-v11-only-topics.md` and the "Sitting v1.1" sections, rerun the generators, and mirror the same in gitgood.dev `content/certifications/`.
- [x] 2027-01-01 CCNA 200-301 guide, questions and deck rewritten for v2.0 (commit in CHANGELOG 2027-01-01); ✅ 2027-01-02 fact-checked line by line against Cisco's v2.0 and v1.1 topic PDFs, errors fixed, all 25 practice questions re-solved blind (25 of 25 match), queued for push. Next: the 2027-02-03 cleanup above.

## llms.txt (2026-12-09)

- [x] ✅ 2026-12-09 live, 200. Was: 2026-12-10 (Claude) after the deploy, check `curl -sI https://cloud.noblerworks.com/llms.txt` is 200 and the key-facts numbers match the home page; then tick engineering-standards TODO (llms.txt, rule 8).

## Search pruning (2026-12-02)

- [ ] 2027-01-13 Judge: Search Console `sc-domain:noblerworks.com`, pages on cloud.noblerworks.com with impressions in the last 14 days vs 52 (2026-11-17..30). Still mostly "Crawled - currently not indexed" (URL Inspection)? Prune deeper: zero-impression `resources/` leaves next.
- [x] 2026-12-02 Template pages + housekeeping noindexed and out of the sitemap (1199 -> 935 URLs); 61 exam landing pages link to their gitGood practice page. Old github.io addresses checked: all 301 here, no duplicates.

## Exam-change alerts (2026-11-24) - noblerworks CHANGELOG 2026-11-24
- [x] 2026-11-24 Exam-alerts box ON in all four sites (backend live, OPTIONS 204, test signup 200). Check 2026-11-25 that the first daily run logged `z2h.alerts_run` with a baseline.

## ✍️ Content refill (loop content-refill; nobler-os docs/LOOPS.md)
- [ ] 2026-12-20 Pat: review 1 loop-drafted guide page(s) ("IPv6 in the cloud"), then `publish per drafts/README.md: drafts/resources/networking-deep-dives/ipv6-in-the-cloud.md` ✏️ 2026-12-29 (todo-sweep): still open - draft still only in drafts/ (added 7fba0dc), no published copy under resources/ in any branch, no later commit
- [ ] 2027-02-06 Pat: review 1 loop-drafted guide page(s) ("Object storage classes and lifecycle rules"), then `publish per drafts/README.md: drafts/learn/concepts/object-storage-classes-and-lifecycle-rules.md` ✏️ 2026-12-31 (todo-sweep): still open - draft still only under drafts/ (ec782c2), no learn/concepts/object-storage* page in git; review is Patrick's
- [x] 2026-12-20 Pat: review 1 loop-drafted guide page(s) ("IPv6 in the cloud"), then `publish per drafts/README.md: drafts/resources/networking-deep-dives/ipv6-in-the-cloud.md`
- [x] 2026-12-13 Pat: review 1 loop-drafted guide page(s) ("VPC peering vs transit gateway vs PrivateLink: connecting networks in the cloud"), then `publish per drafts/README.md: drafts/learn/concepts/vpc-peering-vs-transit-gateway-vs-privatelink.md` ✅ 2026-12-19 fact-checked (AWS/Azure/GCP docs, links resolve) and published to learn/concepts/ (7c6849b); linked from concepts README + topics/networking
- [x] 2026-12-06 Pat: review 1 loop-drafted guide page(s) ("Resource tagging strategy for cost allocation"), then `publish per drafts/README.md: drafts/resources/cost-optimization/resource-tagging-strategy.md` ✏️ 2026-12-09 (todo-sweep): still open - draft still in drafts/ (only commit 1ef95e0), no published copy under resources/cost-optimization, no publish commit ✅ 2026-12-19 fact-checked and published (7c6849b): fixed GCP tags-not-in-billing claim (they have a `tags` export field), added Azure Cost Management tag inheritance
- [x] 2026-11-29 Pat: from 11-15 the `queue-z2h-cloud` loop builds content items (gaps, deepening, new certs) from [QUEUE.md](QUEUE.md) on local `loop/queue-q-NNN` branches; read and land each per QUEUE.md "Landing a built item" (expires 14 days). ✏️ 2026-11-25 not yet: no `loop/queue-q-*` branch waiting (QUEUE.md items are approved or done); re-dated to the 11-29 expiry. ✅ 2026-11-30 expired with nothing to land: no `loop/queue-q-*` branch exists.
- [x] 2026-11-13 Pat: review 1 loop-drafted guide page(s) (""Cloud egress and data transfer costs explained""), then `publish per drafts/README.md: drafts/learn/concepts/cloud-egress-and-data-transfer-costs.md` ✅ 2026-11-30 fact-checked (AWS per-direction source fixed, 2024 exit-egress waivers added) and published to learn/concepts/.
- [x] 2026-11-15 Pat: first `content-z2h-cloud` run (Sundays, pilot since 2026-11-13) drafts into `drafts/`, never built; publish or delete each per [drafts/README.md](drafts/README.md). ✅ 2026-11-30 its one draft (egress) published; drafts/ empty.

## Gap re-check (2026-11-30, verifying a Gemini audit)
- [x] 2026-11-30 STUDY-HUB paths + 3 lab tags moved from DVA-C02/SAP-C02 to DVA-C03/SAP-C03; lab map regenerated.
- [x] 2026-11-30 Datadog Fundamentals (32 Q) and Splunk Core User (33 Q) banks added and indexed; Datadog hostname order, Metrics Catalog and two Splunk note errors fixed.
- [x] 2026-11-30 This site no longer stages `docs/content-gaps-*` / `docs/verification-*` (`EXCLUDED_DOC_GLOBS` in build-site.py; `exclude_docs` alone leaves them in the generated nav and docs index).
- [x] 2026-12-07 Same exclusion for data-, security- and ai-zero-to-hero (data has an uncommitted `exclude_docs` from another session; check its strict build). ✏️ 2026-12-01 ai already excludes them (`exclude_docs` + `REPO_DOCS`, 0 in its sitemap); data + security left. ✅ 2026-12-14 data + security live: content-gaps/verification pages 404, 0 in sitemaps, not linked from /docs/ (their exclude_docs suffice)

## README refresh (2026-11-24)
- [x] 2026-11-24 Same stale gitGood promo (13 banks/608 Q, 1,950+, $64/yr; live is 49 exams, 3,500+, $48/yr) is in the data-, security- and ai-zero-to-hero READMEs + home.md; port this repo's 11-24 wording. ✏️ 2026-12-01 ai README ported; data + security left. ✅ 2026-12-30 data + security `.github/site/home.md` ported to this repo's wording (3,500+ / 49 exams / $48/yr, matches gitgood.dev today): data efa8d8a, security 4c58093. All four sites now current.
- [x] 2026-11-24 Pat: upload `assets/brand/social-preview-1280x640.png` as the GitHub social preview (Settings > General; API can't set it). ✅ 2026-11-30 already set: GraphQL usesCustomOpenGraphImage=true.
- [x] 2026-11-24 Pat: post the Cloud Zero to Hero LinkedIn draft (in the 11-24 session; link cloud.noblerworks.com). ✅ 2026-11-30 suggestion, not a to-do (11-25 rule); draft stays at ~/.cache/scratch/linkedin-cloud-z2h-2026-11-24/post.txt

## Community (2026-10-27)

- [x] 2026-11-07 Cross-site learning paths (7 routes, `learn/learning-paths.md`, byte-identical in all four repos, linked from which-site, learn hub and home). Pushed and live (checked 2026-11-24).
- [x] ✅ 2026-12-01 all 79 URLs 200; 2 retired-cert links swapped (AI-102 -> AI-103, DVA-C02 -> DVA-C03) here + ai. Was: 2026-12-07 re-verify every link in `learn/learning-paths.md` against each repo's `git ls-files` (script: loop the URLs through the four trees) and the matching certs against current exam codes.
- [x] 2026-11-07 'Check yourself' sections (3-4 questions, collapsed `<details markdown="1">` answers) added to all 37 `learn/concepts/` pages.
- [x] 2026-11-07 Port the same 'Check yourself' sections to the sibling sites' concept pages (data-zero-to-hero, security-zero-to-hero, ai-zero-to-hero); same markup, answers drawn only from each page's own text. ✅ 2026-11-08: already on every concept page: data 29/29, security 34/34, ai 38/38; answers not re-verified.
- [x] 2026-11-07 Heading-anchor validation folded into `check-internal-links.py` and `check-code-fences.py` added (ported from data-zero-to-hero); both blocking in `structure-validate.yml`. 784 anchors, 0 broken, 0 unclosed fences; ids match the strict build's on all 1,064 comparable pages.
- [x] 2026-10-27 PR #13 closed with thanks: freemium product link, out of scope per CONTRIBUTING (marketing / paid ads).
- [x] 2026-10-27 Link check #12: real 404s fixed (SAP, Power Platform blog, 4 renamed NVIDIA slugs on ai.); the rest is CI-side connection noise.


## Zero to Hero split (2026-10-21)

- [x] 2026-10-21 Split from cloud-data-ai-security-zero-to-hero on 2026-10-21: data, security and AI content (and their TODO items) moved to data-zero-to-hero, security-zero-to-hero and ai-zero-to-hero; this repo is Cloud Zero to Hero. README, STUDY-HUB, home page, CLAUDE.md, CONTRIBUTING, docs/ARCHITECTURE.md, mkdocs.yml, social card and repo-metadata template rewritten for cloud only.
- [x] 2026-10-21 Repo renamed to `cloud-zero-to-hero`; `check-repo-metadata.py --fix` run (description, homepage).
- [x] 2026-10-27 (custom preview set) Patrick: upload `assets/brand/social-preview-1280x640.png` at GitHub Settings > General > Social preview (no API). Card is the shared Zero to Hero template (`assets/brand/social-preview.html`, 2026-10-21).

---

## Dependabot sweep (2026-10-13)

- [x] 2026-10-13: site toolchain bumped to Pygments 2.21.0, Markdown 3.11, pymdown-extensions 12.1 (#3, #8, #9). Both old and new pins build `--strict` clean; the rendered diff is `&quot;` -> `"` inside code blocks plus small lexer re-tokenisation in 11 pages (shell `case`); no `<em>`/`<strong>` changed despite pymdown 12's BetterEm rewrite.

## Refactor audit (2026-10-01) - found, not started

Read-only fleet audit (9 agents, nothing changed). Each line: effort S (<half day) / M (1-3 days) / L, and the risk of making the fix. 🔴 = a live bug or safety hole.

- [ ] 🟡 `.github/scripts/site_hooks.py` has drifted 360 diff lines from ai-zero-to-hero's port (was genai-research-papers-summarized) - one canonical module both vendor (with a sync check), or record the fork in both. S-M, low.
- [ ] 🟡 Confirm and delete the one-time `glossary-add-anchors.py`, `glossary-autolink.py`, `glossary-upgrade-existing-links.py`. S, low. (checked 2026-10-01, kept: not in CI/hooks, but `.github/AUTOMATION.md` + `CONTRIBUTING.md` document all three as the manual pipeline to re-run on new glossary terms, so they are not one-time migrations. Delete only if that pipeline is retired; roadmap 4.4 covers wiring them.)

## Audit findings (2026-10-02)

- [x] 2026-10-02 🟡 medium - Home page bio hard-coded stale cert counts (`.github/site/home.md:129`, "60 ... 18x"): numbers removed ("multi-cloud certified"); `build-site.py --strict` passes. Goes live on the next push to main (Pages workflow).
- [x] 2026-10-02 🟢 low - README Nobler banner was hotlinked from `Noblerworks/IRONSIGHT`: vendored to `assets/brand/nobler-works-banner.jpg`.
- [x] 2026-11-10 Pat decided: no cert count in the bio; keep "multi-cloud certified" (counts lapse and need upkeep)
- [x] ✅ 2026-11-06: 2026-11-05: Database Specialty lapses - `README.md` (lines ~53 and ~409) and `learn/README.md` line 5 go from 19x multi-cloud / 14x AWS / 64 to **18x / 13x / 63**. (2026-10-20: swept 20x / 15x / 65 -> 19x / 14x / 64 for the 2026-10-21 ML Specialty lapse; source `go-to-market/claims.md`.)

## Retired-exam sweep (2026-10-16)

- [x] 2026-11-21 Packer + Nomad relabelled Study track (HashiCorp lists no such exam; fake cost/questions/weights removed); Vault Associate guide queued as QUEUE Q-003. Vault Ops Advanced + Terraform Infra Eng Pro: wait for Search Console demand.

- [x] 2026-10-16 Checked every Azure guide against Microsoft's [retired-exams page](https://learn.microsoft.com/en-us/credentials/support/retired-certification-exams): nine were retired but unflagged. Now marked RETIRED with `exam-retires:` (status flips to Retired in `certs.json` and the provider tables): MS-900 (2026-03-31), DP-100 (06-01), AI-102 (06-30), AI-900 (06-30), AZ-204 (07-31), AZ-500 (08-31), PL-200 (08-31), plus DP-203 (2025-03-31, date from Microsoft Q&A and third-party posts, not the page) and PL-100 (2024-06-30). The only Azure exam on Microsoft's "retiring in 12 months" list is MS-102, which the repo does not cover.
- [ ] **Successors not built or verified.** Third-party posts report AZ-204 -> AI-200; confirm on learn.microsoft.com before writing any guide. Retired guides (MS-900, AZ-204, PL-100, PL-200) still have practice banks, flashcards and `labs-by-cert` entries; decide whether to keep them as reference or prune.
- [x] 2026-10-16 Ran the same check on the other 26 providers (vendor pages, three read-only agents). Flagged: SCS-C02, MLA-C01 and HashiCorp Consul 003 as retired; SAP-C02 (2026-11-16), DVA-C02 (11-30), ANS-C01 (12-31) and CySA+ CS0-003 (12-22) as retiring. Everything below was found but NOT applied, because the evidence is a search snippet or third-party only, or it needs a content rewrite. Confidence in brackets (H = vendor page read, M = vendor page plus search, L = third-party).
- [ ] **Rewrites that wait on new outlines.** (DVA-C03 and SAP-C03 guides built 2026-11-07 from the published AWS exam guides; both superseded the C02 guides.) Azure exams with content updates AZ-305 (updated 04-17) and AZ-400 (07-27) [H]. RHCSA EX200 is now based on RHEL 10 and the guide says RHEL 9 [H]; EX280 may be on OpenShift 4.22 vs the guide's 4.14 [M]. **Judge 2026-11-14:** which of these are rebuilt or dated. ✏️ 2026-11-02 judged (todo-sweep): FAIL - none rebuilt: no SAP-C03/DVA-C03 dirs under exams/aws; AZ-305/AZ-400 last verified 2026-05-03 (before AZ-400's 07-27 update, no commits since 10-21 split); EX200 README still says RHEL 9 (line 24), EX280 still says 4.14+ (line 24); next: build SAP-C03/DVA-C03 once outlines publish, restructure AZ-400, and bump EX200 to RHEL 10 / check EX280 OpenShift version. ✏️ 2026-11-07 re-dated 2026-11-14: re-judged: still no SAP-C03/DVA-C03 dirs under exams/aws (az-305, az-400 dirs exist; no rebuild) ✏️ 2026-11-15 judged (todo-sweep): FAIL - none rebuilt: no DVA/SAP dirs under exams/aws; no commits to az-305/az-400/redhat since 10-21 split except a 11-07 flashcard add; EX200 README line 24 still says RHEL 9, EX280 line 24 still says 4.14+; next: build SAP-C03/DVA-C03 guides, restructure AZ-305/AZ-400, bump EX200 to RHEL 10 and check EX280 OpenShift version ✏️ 2026-11-23 judged (todo-sweep): FAIL - partly done: DVA-C03 and SAP-C03 guides exist (exams/aws/associate/developer-dva-c03, exams/aws/professional/solutions-architect-pro-sap-c03; earlier checks looked at the wrong path); EX200 line 24 now dated RHEL 10 and EX280 line 24 dated 4.22 (both read 2026-11-22), but EX200 notes still say RHEL 9 (lines 99-100); AZ-305/AZ-400 not rebuilt (freshness.md 2026-05-03, last commit 11-07 flashcards only); next: restructure AZ-305/AZ-400 against current outlines, update EX200 lab/notes to RHEL 10 ✏️ 2026-12-02 judged (todo-sweep): FAIL - unchanged: freshness.md still 2026-05-03 for az-305 and az-400 (only az-400 retirement banner 11-30, retires 2027-02-01, successor AZ-401); EX200 README lines 99-100, fact-sheet objectives and notes/01 still say RHEL 9 (flagged as written for RHEL 9); next: rebuild AZ-305 vs current outline, decide AZ-400 (retiring, maybe skip rebuild for AZ-401), port EX200 notes/lab to RHEL 10 ✏️ 2026-12-10 judged (todo-sweep): FAIL - AZ-400 README now carries the July 27 five skill areas + retirement notice (bb01e50, 12-04); AZ-305 still not rebuilt (3 files at last-updated 2026-05-03, no commits since 12-02); ✏️ 2026-12-29 judged (todo-sweep): FAIL - unchanged: AZ-305 files and freshness.md still 2026-05-03, no az-305/redhat commits since 12-10 (only PL-900 rewrite); RHEL 9 still in 8 EX200 files (practice-plan, scenarios, notes 01/02/05/06 and README/fact-sheet alongside RHEL 10); next: rebuild AZ-305 vs current outline, port EX200 notes/practice-plan/scenarios to RHEL 10; EX200 dated RHEL 10 but README lines 99-100, fact-sheet objectives, notes, practice-plan and scenarios still say RHEL 9; EX280 dated 4.22 (notes written for 4.14); next: rebuild AZ-305 vs the 04-17 outline, port EX200 to RHEL 10 ✏️ 2026-12-21 judged (todo-sweep): FAIL - unchanged: AZ-305 strategy/scenarios/fact-sheet still last-updated 2026-05-03; no commits to exams/azure or exams/redhat since 12-10 except pl-900 (12-19); 8 EX200 files (README, fact-sheet, practice-plan, scenarios, notes 01/02/05/06) still say RHEL 9; next: rebuild AZ-305 vs 04-17 outline, port EX200 to RHEL 10 ✏️ 2026-12-30 needs a session: AZ-305 rebuild vs the 04-17 outline + port 8 EX200 files to RHEL 10 (pairs with the RHCSA notes item); several hours.
- [x] 2026-11-07 Terraform Associate moved to 004 (HashiCorp page + 004 content list read; two new notes, 7 new questions).
- [x] 2026-11-21 Terraform Associate question count / passing score / 003 retirement ✅ 2026-11-22 none is on HashiCorp's cert page, infra-automation page or 004 content list (1 h, $70.50, 2 yr, Terraform 1.12 re-confirmed); fact-sheet's "not verified" stands. Only third parties give 003 retired 2026-01-07.
- [x] 2026-12-13 (Claude) Terraform Associate: re-verify the 003-era sections (objectives 1-3, 5-7) of `exams/hashicorp/terraform-associate` line by line against developer.hashicorp.com/terraform docs. [M] ✅ 2026-12-14 7 notes checked vs developer.hashicorp.com: 18 lines fixed (BSL licence, HCP Terraform name, -reconfigure, partner modules, policy levels, Explorer); 5 claims undocumented, left
- [x] ✅ 2026-12-09 data + security copies now byte-identical to cloud/ai. Was: 2026-12-08 Port the 12-01 learning-paths fix (AI-102 -> AI-103, DVA-C02 -> DVA-C03 links) to the data- and security-zero-to-hero copies (byte-identical rule).
- [x] ✅ 2026-12-01 DVA-C02 marked RETIRED (README, certs.json, indexes); `*-03-revisions` URLs still redirect to the guide index. Was: 2026-12-02 Re-read AWS exam-guide Revisions for SAP-C03/DVA-C03 ✏️ 2026-11-22 no `*-03-revisions` page yet (both URLs redirect to the guide index); fact-sheets already state delivery/validity/languages. SAP-C02 marked retired. Next: mark DVA-C02 retired after 11-30 (`exams/aws/associate/developer-dva-c02/README.md` notice).
- [ ] **Version or code mismatches to confirm, then fix.** Oracle OCI codes -24/-25 are stale (-26 pages exist for Foundations, Architect Associate and Professional [H]; Developer is "Developer Professional" in the catalog [M]); FinOps analyst is "FinOps Certified FOCUS Analyst" and the code "FOCA" is unsourced [L].
- [x] 2026-11-06 GitHub Administration validity corrected to 2 years.
- [ ] **Guides that may not describe a real exam.** (HashiCorp Nomad/Packer done 2026-11-21: Study tracks at `exams/hashicorp/{nomad,packer}/`, old URLs redirect.) (IBM done 2026-11-22: IBM's pages, read in a headless browser, show every IBM Cloud cert withdrawn 2025-12-31; the four guides are marked RETIRED with IBM's codes.) Also unverified: VMware 2V0-21.23 (Broadcom page unreadable), Salesforce Admin/PD1/PD2, AWS PAS-C01 (not on AWS's landing page).
- [ ] **New-guide candidates found** (verify codes first): Terraform Infrastructure Engineer Pro; (KCA, CBA, CNPE and CKNE done 2026-11-07); FinOps AI Value and Technology Value; GitHub GH-600 [L].
- [x] 2026-11-21 KCA guide: Kyverno v1.20 removal ✅ 2026-11-22 v1.20.0 shipped 11-12 and no longer executes legacy types (upgrading page); README + notes 05/06 updated. LF page still gives no question count or passing score (90 min, $250, 2 yr).
- [x] 2026-11-21 CBA guide: frontend system + question count ✅ 2026-11-22 LF page and CNCF curriculum (last changed 2024-10-22) name neither system nor question count/passing score; README now says expect legacy, new system default since v1.49.0 (2026-03).
- [ ] 2027-03-31 CNPE guide: do the two LF Killer.sh simulator attempts before booking (YAML syntax-checked only, never applied). ✏️ 2026-11-22 LF candidate docs read: 15-20 tasks, 64% pass, Kubernetes v1.37, kubernetes.io docs/blog + Quick Reference docs allowed; added to the guide. ✏️ 2026-12-01 needs Patrick: Killer.sh sessions come with a CNPE exam purchase; do it when booking, or propose closing. ✏️ 2026-12-09 (todo-sweep): still open - no commit or doc since 2026-11-22 shows a Killer.sh attempt or a CNPE purchase; needs an exam purchase (money), so Patrick's. ✏️ 2026-12-21 (todo-sweep): still open - no commit since 2026-12-09 and nothing in TODO.md or exams/kubernetes/cnpe shows a Killer.sh attempt or CNPE purchase; needs the exam purchase (money). ✏️ 2026-12-29 (todo-sweep): still open - no commit since 2026-12-21 touches CNPE or Killer.sh; exams/kubernetes/cnpe only lists the simulator in fact-sheet.md, no attempt or purchase recorded. ✏️ 2026-12-30 re-dated in triage (was 2026-11-21): Killer.sh comes with a CNPE purchase; only when Patrick books CNPE
- [x] 2026-11-21 CKNE guide: unfetched pages ✅ 2026-11-22 Cilium global/shared annotations, probes page, controller-manager CIDR flags and kubectl debug all match the notes; LF page still gives no task count, passing score, K8s version or allowed docs (2 h, $445). YAML still never applied.
- [x] 2026-11-07 Splunk Core Certified User and Datadog Fundamentals guides built (new `splunk` and `datadog` providers; pushed and live, checked 2026-11-24). Neither is hands-on verified (no instance or Agent), no practice banks.
- [x] 2026-11-21 Splunk guide: FAQs + blueprint ✅ 2026-11-22 FAQ gives 3-yr validity, 7-day retake wait, 6-attempt cap (added to fact-sheet); blueprint weights unchanged (PDF 2026-10-08); passing score and languages still unpublished.
- [x] 2026-11-21 Datadog guide: confirm counts/outline beyond the July 2022 PDF ✅ 2026-11-22 overview page links a new public guide (2026-08-05): still 75 scored + 15 pre-test, 2 h, no weights; domain 1 now Essential Concepts (+ Datadog observability). Guide updated. Exam code still not stated.
- [x] 2026-11-21 Elastic Certified Observability Engineer ✅ 2026-11-22 page read in a headless browser: 6 objective groups, 3 h, $500, English, hands-on with Elastic docs; queued as QUEUE.md Q-005 with the objectives copied in (no count, pass score, validity or stack version stated).
- [x] 2026-11-21 Other Splunk/Datadog exams ✅ 2026-11-22 Power User queued as QUEUE.md Q-004 (65 Qs, 60 min, $130; blueprint URL in spec) for the queue loop. Datadog Log Mgmt, APM, Cloud SIEM, DBM still unbuilt: queue one when Fundamentals gets traffic.

## Stale cert-page domains (found 2026-10-22, bank expansion)

- [x] 2026-10-22 Cert pages restructured to current guides: GH-200, GH-900, Cloud+, KCNA, SOA-C03, AZ-700, PCNE, Terraform Advanced.
- [x] 2026-11-29 Verify from-memory details flagged in the 2026-10-22 rewrites: PCNE gcloud flags and Terraform Advanced OPA Rego sample. ✅ 2026-11-25 bgp-bps, PBR ilb-ip, SWP import OK; fixed firewall-rules migrate (beta, one mode per call, bind step) and PBR `default-routing`; Rego matches HashiCorp docs, v1 note added.
- [x] (Claude) Reconcile README vs fact-sheet against vendor pages, not each other. ✅ 2026-12-14 public MyLearn exam pages read: 997-26 (90 min/50 q/68%), 1084-26 (now Developer Professional, 90/50/68%), 1085-26 (60 min, unproctored) in guides + certs.json; IBM/PL-900/1072-26 done 11-22.
- [ ] 2027-02-09 Pat: signed in at mylearn.oracle.com, paste 1Z0-1072-26 questions/score and 1Z0-1067-26 details (3rd parties say renamed Cloud Operations Professional; no public Oracle page found). ✏️ 2026-12-31 (todo-sweep): still open - no commits since 12-21 mention it; oci-architect-associate README still says -26 question count/score "were not read"; needs Patrick's Oracle sign-in.
- [x] 2026-12-19 (Claude) PL-900: rewrite notes + practice plan to the July 2026 outline (new Copilot Studio agents note, drop Power BI, Power Pages build), then re-read the study guide for the 2026-12-18 English update. ✅ 2026-12-19 9a17a74: one note per domain (new Copilot Studio agents; Power BI note → Dataverse/admin), plan on 5 domains, no Power BI/Pages build labs; guide re-read: Dec 18 outline, same weights, changes Minor
- [x] 2026-11-06 Salesforce Administrator renamed Platform Administrator (Plat-Admn-201) from the credential page.
- [x] 2026-11-22 VCP-DCV + IBM links ✅ 2026-11-22 Broadcom page (headless browser) still lists 2V0-21.23 (vSphere 8.x Professional); IBM links re-pointed from the ibm-cloud-docs source: iam-iamoverview, account-billing-pricing-charges, -viewingusage, -billusagefaqs, -understand-reports.
- [x] 2026-10-22 All 39 remaining 15-question banks expanded to 30 (new questions carry Key Concept links; Q1-15 in those banks do not).

## Content backlog (gap review 2026-10-16, ranked)

1. **Outage postmortems** beside the 3 existing ones: CrowdStrike 2024 and the Oct 2025 AWS us-east-1 DNS event.
2. **Cert gaps**: observability (Splunk/Elastic/Datadog), (Linux+, Kyverno KCA and Backstage CBA done 2026-11-07).
3. **Concept pages**: day-one Python shipped 2026-11-07 (DR/RPO-RTO and environment variables 2026-10-21).

## Concept gap fill (2026-10-21)

- [x] 2026-10-21 14 concept pages, 3 day-one pages, 2 projects (landing zone, GitOps with Argo CD) added and wired in; see git log.
- [ ] 2026-12-15 Run `gitops-with-argo-cd.md` end to end on kind (✏️ 2026-12-01 re-dated: `kind` still not installed; was 2026-11-22) and fix any command that fails (written, not executed). ✏️ 2026-11-07 re-dated 2026-11-14: docker present but no `kind` binary; install kind first ✏️ 2026-12-30 needs a session: install kind to ~/.local/bin, then a full Argo CD run on kind + fixes (~45 min).
- [ ] `build-a-landing-zone.md` static dry run done 2026-11-07 (43 commands checked, 7 fixed); live run still needs a throwaway AWS account Patrick opens: new email + card at aws.amazon.com, admin access key, `export AWS_PROFILE=<new>`, run Steps 1-7 + Cleanup, fix any failure. ✏️ 2026-11-07 re-dated 2026-11-15: Patrick opens the throwaway AWS account
- [x] 2026-11-04 Add glossary terms the new pages use but `learn/glossary.md` lacks: RPO, RTO, landing zone, SCP, golden path, SPOF. ✏️ 2026-11-07 DONE: RPO, RTO, landing zone, SCP, golden path, SPOF all in learn/glossary.md (commit 1dc6c69); duplicate of the ticked line below
- [x] 2026-11-04 Dry-run `build-a-landing-zone.md` in a throwaway AWS org (never in NW `791588190257` or a client account); fix commands. ✏️ 2026-11-07 DUPLICATE of the static-dry-run line above, which carries the live-run need
- [x] 2026-11-04 Add glossary terms the new pages use but `learn/glossary.md` lacks: RPO, RTO, landing zone, SCP, golden path, SPOF. ✏️ card-docs: Added glossary entries for RPO, RTO, landing zone, SCP, golden path and SPOF in learn/glossary.md
- [x] 2026-11-04 App Mesh reached end of support 2026-09-30: drop it from mesh rows in `resources/service-comparison-*.md`, `microservices-architecture.md`, `certification-roadmap-kubernetes-specialist.md`. ✏️ 2026-11-07 DONE: mesh rows read 'App Mesh retired 2026-09-30' in service-comparison-compute.md, certification-roadmap-kubernetes-specialist.md, microservices-architecture.md (commit 1dc6c69)
- [x] 2026-11-07 Added glossary terms RPO, RTO, landing zone, SCP, golden path, SPOF to `learn/glossary.md`.
- [x] 2026-11-07 App Mesh (end of support 2026-09-30, confirmed on AWS docs) dropped from the mesh rows in `resources/`. 
- [x] 2026-11-07 App Mesh relabelled retired in `exams/aws/shared/services/compute/{ecs,eks,fargate}.md` and the SAP-C02 notes (architecture-pillars, compute-containers, integration-streaming); cited to AWS's end-of-support notice.
- [x] 2026-11-07 Wave 3 shipped: concept pages for eBPF, Backstage, OpenTofu vs Terraform, service quotas, WebAssembly at the edge; day-one `python-for-cloud.md` (samples run in a uv venv; pip/venv commands cited, not run).
- [x] 2026-12-01 superseded by all IBM Cloud certs withdrawn 2025-12-31 (four guides marked RETIRED 2026-11-22). Was: 2026-11-22 IBM wording (Cloud Foundry, Watson Language Translator/Visual Recognition, Certificate Manager -> Secrets Manager, Watson -> watsonx) still unverified: cloud.ibm.com docs return 404/empty to tools on 2026-11-07. Pat: read the pages in a browser, then fix `exams/ibm/cloud-developer`, `cloud-advocate`, `cloud-solution-architect`. ✏️ 2026-11-22 (Claude) Translator + Activity Tracker now IBM-sourced, retired-service callouts added (see "Reword retired-product notes"); ibm-cloud-docs GitHub repos are readable where cloud.ibm.com is not.

## GCP exam refresh (2026-10-14)
- [x] 2026-12-07 PCA `notes/practice-test-traps.md`: lessons from Patrick's missed Tutorials Dojo questions + connectivity pick-one guide; linked from strategy + README. New traps go in that note as he hits them (its cards sit past the deck's 300-card cap).

- [x] 2026-10-14 Workspace Administrator re-levelled to Associate and rebuilt (7 notes, flashcards, 23 scenarios, 45 questions). Strict site build passes; pushed 2026-10-14.
- [x] 2026-10-14 Cloud Architect refreshed to the current guide: weights, four case studies (own words), AI / Agent Platform note, Well-Architected and operations note, 26 new questions, 6 scenarios, shuffled answer key, dead guide link fixed.
- [x] 2026-11-07 (rest of the sweep done: Cloud Architect notes + diagrams; three narrow diagram boxes in `solution-architecture-design.md` keep "Vertex AI" under a naming note) **Rename sweep.** The older Cloud Architect notes (and `resources/`) still say "Vertex AI". Google renamed it Gemini Enterprise Agent Platform on 2026-04-22. Sweep once the names settle; the new AI note carries the mapping.
- [x] 2026-10-14 Answer-position skew fixed repo-wide (150 banks, 2,904 questions) with `.github/scripts/balance-answer-positions.py`.
- [x] 2026-10-14 Length tell fixed: the correct option was the longest in 88% of questions; a first fix overshot to the shortest in 38%, so a second pass assigned each question a target length rank. Both `--check` and `--check-length` now run in the structure-validate workflow. The 76 cross-referencing questions were rewritten; the `offensive-security-oscp.md` stub was deleted (duplicate of `oscp-pen-200`).
- [x] 2026-10-14 The ~70 flagged practice-question keys were checked against vendor docs (AWS, Microsoft, Google, Kubernetes, Snowflake, Databricks, GitHub, Confluent and others) by sourced agent review; 18 keys or questions were corrected and the rest confirmed or tightened. Outcome and sources: [docs/practice-question-key-review.md](./docs/practice-question-key-review.md). Still open there: a handful of unverified facts (IBM Cloud Functions end date, "Anthos is GKE Enterprise", Azure AD naming in az-104/204/305) and the judgment-call questions.
- [x] 2026-10-14 Spot-read 24 random AI-rewritten questions across 24 banks: all had exactly one correct option matching the key. That is 0.8% of the bank, a sanity check and not an audit; keep sampling banks you study from.
- [x] 2026-10-14 "Vertex AI" renamed to the Gemini Enterprise Agent Platform names across exams, resources, topics and practice banks (about 480 replacements, using Google's 56-row rename table; first mention in each file reads "(formerly Vertex AI)"). Left as "Vertex AI" because the table has no entry: Vizier, Explainable AI, Hyperparameter Tuning, Metadata, Components and similar (about 88 lines). Anthos wording not changed (rename to GKE Enterprise not confirmed in Google docs).
- [x] 2026-11-18 PCA case studies: v6.1 still current (guide PDF + four case PDFs checked against Google; no v6.2/v7 URLs). Added questions 67-109 (43, all four cases), a Mermaid diagram per case and 40 recall cards in `notes/case-studies.md`; corrected Altostrat (its legacy is slated to migrate; only EHR's stays). Source: `flashcards/decks/pca-case-studies.cases.json`.
- [x] 2026-11-18 Case product names checked against Google docs (~30 claims): renamed Vertex AI Search for commerce -> AI Commerce Search, Dataplex -> Knowledge Catalog (2026-04-10), Analytics Hub -> BigQuery sharing, Customer Engagement Suite -> Gemini Enterprise for CX, GKE Enterprise -> GKE fleets; Video Intelligence dropped from answers.
- [x] 2026-12-01 Settle Video Intelligence deprecation + GKE Enterprise tier end; sweep PCA notes. ✅ 2026-11-25 VI API deprecated 2026-09-14, shutdown 2027-09-14 (page banner); GKE single offering since 2025-09-02 (release note); 5 notes updated.
- [x] ✅ 2026-12-01 both PDFs re-read: section names + weights match the READMEs (PCA already Agent Platform); `last-updated` bumped. Was: **By 2026-12-01: re-check both exam guides** (Associate Workspace Administrator and Professional Cloud Architect PDFs) for revisions, and update `last-updated`. The PCA guide already mentions products renamed in 2026 (Agent Platform), so expect churn.
- [ ] Scenarios for Workspace (`scenarios.md`) still skew to answer B in places; shuffle when next edited (the analysis text names option letters, so edit by hand).

## Open

- [x] 2026-11-10 Freshness workflow on main; dispatched run 42795027896 green: 175 pages, 40 over 120 days (all `last-updated: 2026-05-03`, 191 d), 46 undated READMEs, none near the 365-day fail.
- [ ] 2026-12-15 Re-verify the 40 fact-sheets from 12 vendors (2026-05-03) on vendor pages, bump `last-updated` (365-d fail: 2027-05-03); date or exempt the 46 undated READMEs. `python3 .github/scripts/check-freshness.py --days 120`. ✏️ 2026-12-30 needs a session: 40 vendor pages + bump last-updated + freshness run; split by vendor across 2-3 sittings.

### 🔴 Link rot backlog (added 2026-09-17, cleared 2026-09-18)

The external link checker had never run (see CHANGELOG 2026-09-17). Sweeps on 2026-09-17/18
checked every external URL for hard 404s, soft 404s and deep links lost to a redirect: **783 dead,
all 783 now repaired**, each replacement fetched and title-checked. The old-to-new record is
[docs/link-rot-2026-09-17.md](./docs/link-rot-2026-09-17.md).

- [x] ~~Decide what to do with the 480 unrepairable links~~ ✅ done 2026-09-18: each repaired by hand to the
      closest live page on the same subject; 6 Amazon QLDB links point at pinned Internet Archive snapshots.
- [x] ~~Your own blog link is dead~~ ✅ done 2026-09-18: the post went with the blog on 2026-09-05. README
      mentions dropped, site footer now links to patricklukewilson.com.
- [x] **Judge by 2026-09-22**: the first repaired weekly link check runs Monday 06:00 UTC. The after-repair run on
      2026-09-18 counted 895 errors across 21,983 checks before this last batch; expect far fewer. Whatever it still
      opens an issue for should be rate limits and bot walls (the 62 below), not removed pages. Open the issue and
      re-check any real 404 in it.
      ✅ 2026-10-02 judged: **the check works, the expectation half-held.** Scheduled runs 2026-09-21 and 09-28 each
      walked 21,981 links in ~32 min (vs 9-14 s before the repair) and opened issues #6 (348 errors) and #7 (405).
      Of #7's errors: 279 `ERROR` are connection failures, 252 of them `cloud.google.com` (rate limiting); all 44 unique
      `cloud.ibm.com` "404"s answer **200** to a browser user agent (bot wall, false). **29 unique URLs are real 404s**
      (re-checked with curl, browser UA, 2026-10-02) - new rot since the 09-18 sweep: GCP cert guides (cloud-developer,
      cloud-network-engineer, professional-cloud-architect, cloud-devops-engineer) and three migration-to-gcp pages,
      finops.org (2), FOCUS_Spec, isc2 CCSP outline, isaca maintain-cert, OWASP LLM03/LLM06, AWS docs (ecr/ecs/sqs
      guide roots, migration evaluator, prescriptive migration guide, PCI scoping whitepaper), az500 lab site,
      pennylane braket, aws quantum research, terraform cert tutorial, LF Argo APA, litmuschaos docs, two IBM sdk-core
      example trees. Two side findings: the issue body is cut at GitHub's 65,536-char limit (the list is incomplete),
      and each week opens a NEW issue without closing the last (#6 and #7 both open).
- [x] **By 2026-10-12: repair the 29 real 404s** listed in the judge line above (same method as the 09-17 sweep:
      fetch + title-check each replacement), then close issues #6 and #7. Consider: accept IBM (`--exclude
      cloud.ibm.com` or treat as bot wall), make the workflow close/update the previous week's issue, and attach the
      full lychee report as an artifact since the issue body truncates.
      ✅ 2026-10-15 done: **32 repaired** (the 29 plus 3 new in the 10-15 lychee report artifact) across 26 content
      files; each replacement fetched and title-checked, old-to-new list in `docs/link-rot-2026-09-17.md`
      "Follow-up repairs 2026-10-15". `check-internal-links.py`: 5,106 internal links, 0 broken. Issues #6, #7, #10
      and #11 closed. The three workflow ideas above are not done - next line.
- [x] 🟡 `link-check.yml`: close/update the previous week's issue instead of opening a new one each Monday,
      and decide on the 44 `cloud.ibm.com` bot-wall "404"s (exclude or accept). The report artifact already exists
      (`lychee-report`). S.
      ✅ 2026-10-17 `--exclude 'cloud\.ibm\.com'` added to the lychee args; the issue step now looks up the open
      `link-check` issue (`gh issue list`) and passes it to peter-evans as `issue-number`, so the Monday report
      rewrites that issue instead of opening a new one (no open issue -> it opens one). YAML parses; NOT run in
      Actions (nothing pushed).
- [x] ✅ 2026-10-22 judged the 10-19 run: opened #12 (no open issue existed, so the update path is still unrun); 3 real breaks fixed here, the rest moved to data/ai repos in the split.
- [x] **Judge 2026-10-27:** the 10-26 Monday run rewrites #12 instead of opening #13 (`gh issue list --label link-check`). ✅ 2026-10-29: scheduled run 40320699752 opened no new issue (#13 is an unrelated PR); #12 was updated, then closed 10-27.
- [ ] 🟡 Link-check noise: 130 of #12's 257 errors are `cloud.google.com` refusing the Actions runner ("Connection failed"); lower lychee concurrency for that host or exclude it. S.
- [x] 2026-11-10 superseded by "Reword retired-product notes, remaining" below (OpsWorks, Log Analysis, Cloud Functions done 2026-11-07; the IBM rest and PAS-C01 are listed there).
- [x] 2026-11-22 Spot-check the retired-product replacements ✅ 2026-11-22 PAS-C01 marked retired (last day 2024-04-29, AWS T&C blog); IBM notes now carry retired-service callouts (Translator, Visual Recognition, Certificate Manager, Cloud Foundry). Rest under the line below.
- [x] **Spot-check the retired-product replacements (by 2026-10-31).** These links now reach the successor product, ✏️ 2026-11-06: card-verify: the replaced links are still surrounded by notes that teach Watson and Cloud Foundry as current (`exams/ibm/cloud-advocate/notes/03-ai-devops-and-security.md:17`, `:14 ✏️ 2026-11-06: card-verify: `exams/ibm/cloud-advocate/notes/03-ai-devops-and-security.md` still teaches Watson as current (line 17 heading "## Watson AI Services", line 21 "IBM Watson provides pr ✏️ 2026-11-07 SUPERSEDED by the 2026-11-22 spot-check line above, which carries the 11-06 card-verify findings
      but the surrounding notes may still teach the retired one: OpsWorks, IBM Watson and Cloud Foundry
      (`exams/ibm`), AWS SAP specialty exam. The report lists every replacement.
- [x] 2026-12-06 Reword retired-product notes, remaining ✏️ 2026-11-22 done: Language Translator (IBM apidocs: EOS 2024-06-10, withdrawn 2024-12-10), Activity Tracker (ATR notes: ended 2025-03-30), PAS-C01 retired, callouts on VR/CertMgr/CF. ✏️ 2026-11-25 IBM-sourced dates added for CF, VR, CertMgr, Cloud Functions (8 callouts). Left: watsonx rewrite of `exams/ibm` notes [M]. ✅ 2026-11-29 watsonx renames (Assistant, Studio -> watsonx.ai Studio, WML -> watsonx.ai Runtime) + Watson IoT sunset callouts on all Watson sections, IBM-sourced; body kept as the withdrawn exams taught it
- [ ] **Content checks the sweep surfaced** (links fixed, content may be stale):
  - 15 citations of retired IBM services now point at the official successors (listed in the report); the surrounding IBM notes may describe the retired products.
- [ ] **62 URLs could not be checked** (bot protection or sign-in, mostly vendor cert pages and Cisco docs). Spot-check by hand; listed at the end of the report.

### 🟠 Discoverability (added 2026-08-31, updated 2026-09-17)

- [x] ~~Per-page meta descriptions, shorter titles, BreadcrumbList JSON-LD, IndexNow on deploy~~ ✅ done 2026-09-28
      (CHANGELOG 2026-09-28). Baseline for judging it, GitHub traffic 2026-09-14..28: 248 views / 99 uniques;
      referrers github.com 13, chatgpt.com 10, Bing 6, Google 5, DuckDuckGo 1. 40 stars, 20 forks.
- [x] ~~Google Search Console property~~ ✅ done 2026-09-28: URL-prefix property
      `https://cloud.noblerworks.com/` verified by meta tag
      (`mkdocs.yml` `extra.google_site_verification`) through the Site Verification API as the `nobler-reporting`
      service account (API enabled on project 822136630919 for this). Owners: that SA and pat@noblerworks.com.
      `sitemap.xml` submitted the same day.
- [x] ✅ 2026-11-07 PASS (sitemap read 11-06, 1,073 URLs, 0 errors; home + `/STUDY-HUB/` "Submitted and indexed") **2026-11-01 check** (re-dated 2026-10-15 after the FAIL below; was 2026-10-12): Search Console → Sitemaps shows the sitemap as read (not pending) with ~2,000
      discovered URLs, and Pages → Indexed is above zero.
      ✏️ 2026-10-15 judged: 🟠 HALF - the sitemap (submitted 2026-09-29) is still `isPending: true`, never
      downloaded, 0 errors, so Google has discovered none of the 2,066 URLs from it. Indexed IS above zero: the home
      page is "Submitted and indexed" (crawled 2026-09-29), and 1 page had 8 impressions / 1 click 09-15..10-14;
      `/STUDY-HUB/` is "URL is unknown to Google". The sitemap serves fine (200, `application/xml`). Read via the GSC
      API as `nobler-reporting`. Next (Pat, 2026-10-28, browser): resubmit the sitemap and Request indexing on
      `/STUDY-HUB/`; re-check 2026-11-01.
- [x] ✅ 2026-12-10 Site analytics: one opt-in GA4 property (569180917, `G-K9G8T8XMYR`) for all seven content subdomains, split by hostname. Cloudflare analytics skipped unless exact counts are needed.
- [x] 2026-12-17 (Claude) GA4 property 569180917 shows hits by hostname from real visitors who accepted; then add it to the Nobler OS Traffic tab (`ga-properties.ts` + `analytics-api.ts`). ✅ 2026-12-19 12-05..12-18 users: ironsight 190, ai 41, wargames 27, cloud 12, security 9, data 7, forbidden 3; Traffic tab card nobler-os 4f2cacde6 (pushed, deploys at idle)
  - **Then Patrick, one click:** GA Admin → Search Console links → link the property to the Search Console
    property created 2026-09-28 (no API for this).
- [ ] **Patrick: Bing Webmaster Tools** → Import from Google Search Console once the property above exists
      (IndexNow already pings Bing on every deploy; Webmaster Tools shows what it did with them).
- [x] ~~IndexNow first submission~~ ✅ done 2026-09-28: the deploy step got the expected first-run 403
      `SiteVerificationNotCompleted`; `notify-indexnow.py --all` minutes later was accepted (HTTP 200, 2,043 URLs).
- [x] 2026-10-20 ✅ **2026-10-05 check** (✏️ 2026-10-20: run 39078323231, 2026-10-17, prints `IndexNow: 2 URL(s)` / `IndexNow accepted: HTTP 200`): open the next "Docs site" run's "Notify IndexNow" step; it should now say
      `IndexNow accepted`. If it 403s again, the key file at the site root is not being served - check
      `https://cloud.noblerworks.com/<key>.txt` (key in `.github/site/indexnow-key.txt`).
- [x] **2026-10-28 judge**: re-pull `gh api repos/PatrickWiloak/cloud-zero-to-hero/traffic/popular/referrers`. ✅ 2026-10-29: Google 20 + Bing 2 = 22 per 14 days (target > 11). Indexed-pages half waits on the Search Console line below.
      Target: Google + Bing referrals above 11 per 14 days (baseline above), and new pages showing in
      Search Console → Pages → Indexed (if the property exists by then).
- [x] 2026-10-21 Moved to `cloud.noblerworks.com` (Route 53 CNAME, NW) + robots.txt; no redirect needed (never indexed).
- [x] ✅ 2026-10-31 submitted via API (read, 1,075 URLs, 0 errors); 2026-11-01 Patrick (moved from 10-28): Search Console `sc-domain:noblerworks.com` -> submit `https://cloud.noblerworks.com/sitemap.xml`.
- [x] ~~CompTIA A+ (220-1201/1202)~~ ✅ done 2026-09-28 - the biggest-search-volume gap.
- [ ] 2027-02-09 Pat (2 min, browser): **confirm the A+ voucher price** (11-06: store URL redirects away headless; third parties say $249-$274) on the CompTIA store (US) and replace the "not verified" ✏️ 2026-12-12 (todo-sweep): still open - exams/comptia/a-plus/fact-sheet.md and README.md still say "Not verified", and git log since 11-06 has no price commit ✏️ 2026-12-21 (todo-sweep): still open - fact-sheet.md, README.md and flashcards.csv still say "not verified"; no commits under exams/comptia/a-plus since 11-06 ✏️ 2026-12-29 (todo-sweep): still open - fact-sheet.md, README.md and flashcards.csv still say "not verified"; git log since 11-06 under exams/comptia/a-plus is empty; needs Patrick's browser check of the CompTIA store
      line in `exams/comptia/a-plus/fact-sheet.md` (CompTIA renders prices client-side; no official figure was readable). ✏️ 2026-11-22 re-tried with a headless browser: shop.comptia.org product pages still redirect to comptia.org; still needs you. ✏️ 2026-12-04 (todo-sweep): still open - A+ fact-sheet and README still say price not verified; no commit since 11-01 shown for those files or TODO.md, and no other TODO line, records a store check.
- [x] 2026-11-07 CompTIA **Linux+ (XK0-006, V8)** guide built from the official objectives PDF v5.0 and the CompTIA page: `exams/comptia/linux-plus/`, 5 notes, 20 questions, flashcards, lab map.
- [ ] 2027-02-09 Pat (2 min, browser): confirm **Linux+ price and validity** on the CompTIA store/CE page (neither is on the Linux+ page; fact-sheet says "not verified"), and the XK0-005 retirement date (third party says 2026-01-13). ✏️ 2026-11-22 headless browser: Linux+ page matches fact-sheet (XK0-006, 90 Qs max, 90 min, 720, English, est. retire 2028) but shows no price; shop.comptia.org voucher page redirects headless. Still needs you. ✏️ 2026-12-04 (todo-sweep): still open - fact-sheet and README still say price and XK0-005 date not verified (validity: 3 years via CE FAQ, CEU count unverified); no later commit or TODO line records a store check. ✏️ 2026-12-12 (todo-sweep): still open - linux-plus README and fact-sheet still say price/XK0-005 date "not verified", no commits to exams/comptia since 12-04. ✏️ 2026-12-21 (todo-sweep): still open - linux-plus README and fact-sheet still say price/XK0-005 date "not verified", last commit to exams/comptia/linux-plus is 2026-11-07, no later TODO line records a store check. ✏️ 2026-12-29 (todo-sweep): still open - README and fact-sheet still say price and XK0-005 date "not verified", no commits to exams/comptia since 12-20 touch it, no TODO line records a store check; needs your browser.
- [ ] **Patrick: distribution** (stars come from here, not from SEO). Submit to awesome lists
      (awesome-certifications, awesome-aws, awesome-azure, awesome-kubernetes); post one
      useful page each to r/AWSCertifications, r/AzureCertification, r/CompTIA, r/kubernetes, linking back.
- [x] ~~Commit and push `LICENSE` (CC BY 4.0) and `LICENSE-CODE` (MIT)~~ ✅ done 2026-08-31 in
      f3b8faf. GitHub reports the repo as CC-BY-4.0.

Backlog derived from the repo-wide gap analysis in
[docs/improvement-roadmap.md](./docs/improvement-roadmap.md) (2026-07-28). See that
document for evidence, counts, and reasoning behind each item.

Add items as `- [ ] task`, grouped by priority or theme. Mark done inline:
`- [x] ~~task~~ ✅ done YYYY-MM-DD`.

### Priority 1 - correctness

- [x] ~~Fix `build-freshness-ledger.sh` path bug, then regenerate `docs/freshness.md`~~ ✅ done 2026-07-29 (cleared 191 broken links)
- [x] ~~Rewrite 87 absolute `/exams/...` links as relative~~ ✅ done 2026-07-29
- [x] ~~Repoint or remove 28 links to the old directory layout~~ ✅ done 2026-07-29
- [x] ~~Update `STUDY-HUB.md` provider table~~ ✅ done 2026-07-29 (added ISACA, Offensive Security, Palo Alto, ServiceNow, VMware; corrected AWS 18, CompTIA 4, Cisco 2, Salesforce 3)
- [x] ~~Update cert/provider badge counts~~ ✅ done 2026-07-29 (133 certs / 26 providers, not 127/27 - see note below)
- [x] ~~Split `link-check.yml` into a blocking internal-link job and an advisory external-URL job~~ ✅ done 2026-07-29
- [x] ~~Fix cert discovery in `validate-cert-structure.sh` and `build-freshness-ledger.sh`~~ ✅ done 2026-07-29

> **Count correction.** The gap analysis first reported 127 certs because both scripts
> discovered cert dirs by looking for a `notes/` subdir, which skipped the 10 certs whose
> notes were never drafted. Counting by `fact-sheet.md` gives 137 cert dirs: 133
> certifications across 26 providers, plus 4 Anthropic study tracks. Both scripts now use
> `fact-sheet.md`, so the validator checks all 137 instead of 127.

### Priority 2 - content substance

- [x] ~~Write notes for the 10 outline-stage certs~~ ✅ done 2026-07-29. All now active with drafted notes, links restored, banners removed. No cert is at outline stage.
  - [x] ~~comptia/cysa-plus~~ (4 notes)
  - [x] ~~comptia/network-plus~~ (5 notes)
  - [x] ~~cisco/ccnp-enterprise-encor-350-401~~ (6 notes)
  - [x] ~~isaca/cisa~~ (5 notes)
  - [x] ~~isaca/cism~~ (4 notes)
  - [x] ~~offensive-security/oscp-pen-200~~ (6 notes)
  - [x] ~~palo-alto-networks/pcnsa~~ (4 notes + scenarios + strategy)
  - [x] ~~salesforce/platform-developer-2~~ (6 notes + strategy)
  - [x] ~~servicenow/csa~~ (6 notes + scenarios + strategy)
  - [x] ~~vmware/vcp-dcv-2v0-21-23~~ (6 notes)
- [x] ~~Resolve the diagram standard~~ ✅ done 2026-07-29 - Mermaid is now the documented default, PNG the exception. Updated `CLAUDE.md`, `docs/ARCHITECTURE.md`, `CONTRIBUTING.md`, `assets/diagrams/README.md`.
- [x] ~~Add index READMEs to the 21 provider directories that lack one~~ ✅ done 2026-07-29 (all 27 now generated from `docs/certs.json`; the 6 hand-written ones kept their editorial content)
- [x] ~~Complete `aws/professional/genai-developer-aip-c01`~~ ✅ done 2026-07-29 - practice-plan, scenarios, strategy written. Structure validator is at zero warnings.
- [x] ~~Move `exams/aws/genai` under `foundational/`; reconcile `azure/genai` and `gcp/genai` placement~~ ✅ done 2026-07-29 (AI Practitioner moved to `exams/aws/foundational/ai-practitioner-aif-c01/`; the Azure and GCP dirs are study tracks, kept in place and now counted as `track` rather than certification)
- [x] ~~Replace the 2 remaining `last-updated: YYYY-MM-DD` placeholders~~ ✅ 2026-07-29 - not applicable. Both live inside ```yaml fenced blocks in `CLAUDE.md` and `CONTRIBUTING.md` that document the frontmatter convention. The original scan did not skip code fences. No stale frontmatter exists.

### Priority 3 - leverage

- [x] ~~Build `docs/certs.json` from fact-sheets; generate the hub table and provider indexes from it~~ ✅ done 2026-07-29 (CI fails if either is stale). Freshness ledger still generates independently - fold it in if it drifts.
- [x] ~~Add practice questions for uncovered certs~~ ✅ done 2026-08-09/10 across PR #1 and follow-ups. Coverage is **151 of 151** cert directories, not the 47 this line claimed until 2026-09-17; `resources/practice-questions/README.md` has said so since August. The item is left here checked rather than deleted because it was the largest single piece of content work in the repo.
- [x] ~~Add Tier 1 certifications~~ ✅ done 2026-08-09. All 13 added: SC-100, SC-300, **SC-401** (SC-400 is retired and was replaced by SC-401 - the roadmap entry was out of date), PL-300, the five CNCF associates (OTCA/CGOA/CAPA/CCA/CNPA), ISC2 CC, Oracle OCI AI Foundations + OCI GenAI Professional, Google Generative AI Leader. 137 → 150 cert directories, each with README, fact-sheet, practice-plan, scenarios, strategy, domain notes, a practice question bank, and a generated flashcard deck.
- [x] ~~Stagger `last-updated` re-verification by provider batch~~ ✅ done 2026-07-29 - `check-cert-freshness.py` assigns each provider a review month and reports what is due. The rotation exists; the re-verification work itself is ongoing (12 certs due in month 7).

### Priority 4 - differentiation

- [x] ~~Per-cert `flashcards.csv` (Anki-importable)~~ ✅ done 2026-07-29 - 80 decks, 6,487 cards. 57 certs fall below the 15-card threshold and get no deck; raising that means writing more `- **Term** - definition` lines in their notes.
- [x] ~~Map labs to the certs they support~~ ✅ done 2026-07-29 - 15 labs mapped to 46 certs, generated both directions. 91 certs still have no lab.
- [x] ~~Add `status:` and `exam-version:` frontmatter plus a revision-warning script~~ ✅ done 2026-07-29 - `status` is derived in `certs.json` rather than hand-declared (no drift). `exam-version:`/`exam-retires:` are optional frontmatter, seeded on the 4 retired AWS certs; `check-cert-freshness.py` warns ahead of a known retirement.
- [x] ~~Wire `check-orphan-links.sh` into CI~~ ✅ done 2026-07-29 - runs advisory (never blocking, since orphan detection is heuristic). Orphans are currently 0.
- [x] ~~Prune `.claude/settings.json`~~ ✅ done 2026-07-29
- [x] ~~Publish the repo as a searchable site~~ ✅ done 2026-08-14 - MkDocs Material on GitHub Pages, generated from the markdown tree by `build-site.py`. See below.

---

## Completed 2026-08-14 - published as a searchable website

The repo's 3.0M words had no search: navigation was GitHub's file listing. Every
page is now also published at
[cloud.noblerworks.com](README.md).

The markdown tree is unchanged and stays the source of truth. `build-site.py`
adapts the tree to MkDocs at build time rather than restructuring the tree for
MkDocs, so there is no second copy of any page.

- [x] `.github/scripts/build-site.py` - staging, generated directory landing
      pages, fence-aware link rewriting, and all 2,032 nav entries generated from
      the tree plus `docs/certs.json`
- [x] `mkdocs.yml` (hand-maintained, no `nav`), `requirements-docs.txt` (fully
      pinned), `.github/site/extra.css`
- [x] `.github/workflows/docs-site.yml` - `--strict` build blocks every PR;
      deploys to Pages on push to main
- [x] Docs updated: README, CONTRIBUTING (local preview), `docs/ARCHITECTURE.md`
      (design + conventions), `.github/AUTOMATION.md`, CHANGELOG

### Defects the strict build surfaced and fixed

All three were broken on GitHub too, and none was catchable by the existing
link checker:

- [x] An unclosed code fence in `exams/gcp/cloud-architect/notes/compute-containers.md`
      swallowed ~130 lines including four headings. A stray duplicate fence in the
      same file compounded it. A repo-wide scan found no other instance.
- [x] 14 broken heading anchors: `resources/community-resources.md` (11 - its
      whole table of contents), `README.md`, `docs/improvement-roadmap.md`, and one
      AWS note. Most omitted the leading hyphen an emoji heading produces.
- [x] Links into `.templates/` had no working site target; it is staged as
      `provider-resources/` and the ~144 inbound links are rewritten.

### Follow-ups closed 2026-08-14 (same day)

- [x] ~~**Pages must be enabled once**: Settings > Pages > Source > **GitHub
      Actions**~~ ✅ enabled via `gh api -X POST .../pages -f build_type=workflow`;
      the previously failing deploy job was re-run and the site is live. Verified
      200 on the homepage, Study Hub, a deep cert page, a generated directory
      index, and the staged `provider-resources/`.
- [x] ~~Theme was Material's default indigo~~ ✅ switched to monochrome (Nobler
      Works house style). `mkdocs.yml` sets `primary: custom` / `accent: custom`
      on **all three** palette entries - the auto entry renders before the palette
      JS runs, so leaving it unset kept showing indigo - and the black/white
      values live in `.github/site/extra.css`. Links carry underlines instead of
      colour, and slate's blue-grey dark surfaces are overridden to neutral black.
      Dark mode is true `#000000` as of the same day: the banners are flattened
      PNGs on pure black, so a near-black page drew a rectangle around each one.
- [x] ~~The themed site still read like a styled README~~ ✅ same day, restyled
      to the gitGood design language, extracted from gitgood.dev's source: green
      accent (`#22c55e`) on links/CTAs/hover borders/glow shadows, Geist + Geist
      Mono, centred staggered hero with accent kickers, card hover = accent
      border + tinted shadow + 2px lift. Also fixed two dark-mode defects the
      monochrome pass shipped (black-on-black hero buttons, washed-out h1),
      hid the header's star/fork repo widget, and stripped leading heading
      emoji on the site only (`strip_heading_emoji()` in build-site.py pins
      each original anchor slug, so no inbound anchor link moved; the repo
      markdown and the sidebar's landmark labels are untouched). See
      CHANGELOG 2026-08-14.
- [x] ~~Both sidebars were rendered, and the populated one appeared to switch
      sides between pages~~ ✅ `navigation.tabs` off, so the left sidebar is the
      same full tree everywhere, and `toc.integrate` folds the page contents into
      it so there is no right column. `toc.integrate` alone drops the ToC on
      every section-index page - Material only emits it for leaf pages - so
      `.github/site-overrides/partials/nav-item.html` overrides that partial.
      **This couples the repo to Material's template internals**: after a version
      bump, re-copy the partial, re-apply the marked block, and check a cert
      landing page by eye. A `--strict` build will not catch a drifted template.
- [x] ~~No promotion of gitGood.dev, the flagship product~~ ✅ promo block in the
      README header and on the landing page, with `assets/brand/gitgood-banner.png`
      cropped from gitGood's loading splash (it ships no marketing banner, and the
      splash carries a progress bar and an "84%" label). Copy names 21
      role-targeted paths and the cert banks by exam code, for search; the long
      lists sit in a collapsed `<details>` so they cost no visible height.
- [x] ~~README counts drifted unnoticed~~ ✅ `check-readme-counts.py` added and
      wired into `structure-validate.yml` as a blocking check. It caught "37
      concept pages" (actually 46), "8 topic indexes" (actually 13), and the
      `2.6M words` figure copied out of the dated `improvement-roadmap.md`
      snapshot (the tree is at 3.0M). Run `--fix` when you add content.
      Then it caught a bug in itself: the first version walked the filesystem
      and counted the `.site-src/` staged copy a local site build leaves behind,
      reporting 6.1M words against a real 3.0M. It now counts via `git ls-files`,
      so no build artifact can inflate a total.
- [x] ~~The site's home page was the repo README~~ ✅ `.github/site/home.md` is
      now rendered over the staged `README.md` by `build-site.py`: hero with
      three entry points, counts strip, four pillars as cards, a two-column jump
      list, 27 provider chips, and the three most recent release notes. GitHub
      keeps its repo front page; the site gets a landing page. No number is typed
      into it - every figure is a token filled from `certs.json` and
      `check-readme-counts.py`, and the release notes are extracted from the
      README, so neither page can drift from the other.
- [x] ~~The README's per-provider table was stale in 8 of 22 rows and missing 5
      providers~~ ✅ Kubernetes/CNCF read 7 against 12, Azure 23 against 26,
      CompTIA 2 against 4, Oracle 5 against 7; ISACA, Offensive Security, Palo
      Alto Networks, ServiceNow and VMware had no row at all, five days after the
      Tier 1 batch added them. The table is now **generated** by
      `build-provider-indexes.py` between markers, like the `STUDY-HUB.md` one,
      so counts and the row set come from `certs.json`.
- [x] ~~The table's "Highlights" column was hand-written and unchecked~~ ✅ It is
      one curated string per provider in `PROVIDER_HIGHLIGHTS`, shared by both
      tables, and the generator refuses to run if a provider has no highlight or
      no `PROVIDER_EMOJI` icon - so a new provider fails CI instead of rendering
      a blank row. Four lines were describing half a provider and were feeding
      STUDY-HUB while they did: Kubernetes/CNCF listed 7 of 12, ISC2 omitted CC,
      Oracle omitted both OCI AI certs, AWS omitted GenAI Developer. All fixed,
      and both tables now say plainly that Highlights is a sample and the Certs
      column is the total.
- [x] ~~Two scripts could rewrite the README's provider rows~~ ✅ The stopgap
      provider-table check in `check-readme-counts.py` was removed once the table
      became generated. Its `--fix` would have corrected a count *inside* a
      generated block, leaving the generator reporting the file stale. One table,
      one owner.
- [x] ~~The "Repository Statistics" block was outside CLAIMS~~ ✅ It still read
      37 concept pages against 46, 8 topic indexes against 13, and 5 compliance
      guides against 8 - the same drift the checker was written to stop, in the
      one section that is nothing but counts. 17 numbers added to `CLAIMS`,
      including the three restated in the repository-structure block.

### Known follow-ups

- The search index is 28 MB uncompressed. It is lazy-loaded and served gzipped,
  but if first-search latency becomes a complaint, the options are splitting the
  index per section or excluding the deepest cert notes from it.
- `PROVIDER_HIGHLIGHTS` is the last hand-written thing in either provider table.
  Nothing can check that a sample is a *good* sample, only that it exists - so a
  provider that gains a cert can still keep a blurb that does not mention it. The
  blast radius is now one string feeding both tables rather than two that drift
  apart, and both tables state that Highlights is a sample. Worth a look whenever
  a provider's count changes.

---

## Completed 2026-08-09 - content gap expansion

A repo-wide gap analysis found four holes. All four are now closed. Counts below
are measured, not estimated.

### Tier 1 certifications (13 added)

- [x] Microsoft: SC-100, SC-300, SC-401, PL-300
- [x] CNCF: OTCA, CGOA, CAPA, CCA, CNPA
- [x] ISC2 CC - the free, no-prerequisite entry point the "zero to hero" framing
      implied but the repo did not have (the security path started at Security+)
- [x] Oracle: OCI AI Foundations, OCI Generative AI Professional - Oracle had five
      certs here and zero AI ones
- [x] Google: Generative AI Leader
- [x] OTCA also closes the "no observability certification anywhere in exams/" gap,
      and CCA is the only cert in the repo teaching eBPF

### Learn pillar

Was 54k words against 2.17M in `exams/`.

- [x] 8 new concept pages: caching, SQL vs NoSQL, load balancing, secrets
      management, autoscaling, deployment strategies, cloud cost basics, GPUs for AI
- [x] 3 new day-one pages: file permissions, JSON and YAML, reading error messages
- [x] `topics/platform-engineering.md` hub
- [x] Concepts index gained a Data and Databases section; 34 → 46 concept pages

### Practice questions

- [x] 13 new banks, one per new cert. Coverage 34/137 → 47/150

### Housekeeping

- [x] All generated indexes rebuilt: `docs/certs.json`, 27 provider indexes,
      STUDY-HUB table, flashcards (90 → 103 decks, 9,545 cards), lab map, freshness
- [x] Hand-maintained counts corrected in README, STUDY-HUB, CLAUDE.md, learn/README
- [x] `.cspell.json` extended with 100+ legitimate technical terms
- [x] Validators at zero: structure 0 failures / 0 warnings, 4,053 internal links
      0 broken, frontmatter 0 failures, orphans 0

### Known follow-ups

- Practice question banks for the 103 certs that still have none
- 47 certs remain below the 15-card flashcard threshold; raising them means writing
  more `- **Term** - definition` lines in their notes
- `markdownlint` MD060 (table-column-style) fires across the whole repo, including
  files untouched by this work. It is a newer rule than the pinned CI action, so it
  is version drift rather than a content defect. Decide whether to disable it in
  `.markdownlint.json` or reformat every table

---


## Content gaps (2026-11-07 review)

Plan: [docs/content-gaps-2026-11-07.md](docs/content-gaps-2026-11-07.md). Wave 1 (currency) and the cert items are already listed above.

- [x] 2026-11-07 Wave 2 (all but Python): postmortems CrowdStrike 2024 + AWS DynamoDB DNS Oct 2025 (from vendor reports), platform engineer + Kubernetes interview guides, CI/CD + Terraform state troubleshooting, Kubernetes cost page. Day-one Python still open above.
- [x] 2026-11-25 Gap review [docs/content-gaps-2026-11-25.md](docs/content-gaps-2026-11-25.md): 5 waves (wave 5 labs need a live run) ✅ 2026-11-25 listed in nobler-os content.json (`14b3b2568`), loop builds waves 1-4; Wave 1 freshness.md regenerated by hand.
- [ ] Wave 3: concept pages - eBPF, Backstage/developer portals, OpenTofu vs Terraform, service quotas, Wasm at the edge.
- [ ] Wave 4: flashcard decks built for 18 of 21 guides (Terraform Associate, RHCSA, AZ-400, ANS-C01, GCP DevOps and 13 more). Left: AZ-204, Consul Associate, PL-100 are retired, so no deck unless kept as reference; labs for certs with none.
- [x] 2026-11-22 Open verification leftovers ✅ 2026-11-22 OpsWorks settled as "May 2024" (ledger); Activity Tracker now IBM-sourced (2025-03-30); EX200 page says RHEL 10, EX280 page OCP 4.22 (fact-sheets fixed; price/pass score not on pages). Salesforce terms still unread (403).
- [ ] 2026-12-21 RHCSA notes: re-check each of the 10 EX200 objective groups against RHEL 10 docs (notes written for RHEL 9; exam page says RHEL 10 since at least 2026-11-22). EX280 notes likewise vs OCP 4.22 objectives. [M] ✏️ 2026-12-14 (todo-sweep): re-dated 2026-12-21 - [M] note-by-note review of 10 objective groups plus EX280 against vendor docs and edits to the notes; too big for a read-only sweep check, needs a content pass ✏️ 2026-12-30 needs a session: content pass, 10 EX200 groups vs RHEL 10 docs + EX280 vs OCP 4.22; do with the AZ-305/EX200 rewrite item.
- [x] 2026-12-13 Open cert facts (ledger "Still unverifiable") (✏️ 2026-12-01 re-dated from 12-06: left items are Linux+ (Pat's browser line) and the SAP-C03 DR figure) ✏️ 2026-11-22 settled: `createBackstageTheme` absent from @backstage/theme API (report.api.md, master 11-21); Kyverno v1.20 chart resourceFilters added to KCA note 02; Terraform unpublished (see above). Left: Linux+ price/delivery/CEUs/XK0-005 date; SAP-C03 DR figure (image). ✅ 2026-12-19 SAP-C03 DR figure read as image: Hours / 10s of min / Minutes / Real-time, fact-sheet + note 04 fixed (23636cd); Linux+ left on its own Pat line
