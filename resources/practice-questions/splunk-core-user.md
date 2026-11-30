---
last-updated: 2026-11-30
---

# Splunk Core Certified User - Practice Questions

33 original questions for Splunk Core Certified User prep, weighted toward Basic Searching (22%) and Using Fields in Searches (20%) and spread across the other six blueprint domains.

> **Cert page:** [exams/splunk/core-user/](../../exams/splunk/core-user/)

---

### Question 1
**Scenario:** A team wants application logs from 200 Linux servers to reach Splunk. They need a small program on each server that reads the log files and sends the data on for storage, doing very little processing itself. Which component fits?

A. A search head installed on each server to collect and display the local logs
B. An indexer installed on each server so the events are stored where they are created
C. A universal forwarder installed on each server to send the data to the indexers
D. A KV Store collection on each server that the indexers read from on a schedule

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** Forwarders ingest data and pass it on, usually to an indexer, and Splunk's docs call the universal forwarder the right choice for most purposes. Indexers (B) receive, index and store data centrally rather than running on every source. A search head (A) handles search requests, and a KV Store (D) is a lookup store, not a collection agent.
</details>

---

### Question 2
**Scenario:** An analyst types a search in Splunk Web. The data she needs is spread across four indexers. Which component sends her request to those indexers and merges the results back for her?

A. The universal forwarder that originally sent the data, because it tracks where each event went
B. The search head, which directs search requests to the indexers and consolidates the results
C. The first indexer in the list, which acts as the coordinator for all the other indexers
D. The deployment's license manager, which routes each search to the indexers that hold the data

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** Splunk describes search management as handling search requests and consolidating the results back to the user, and that is the search head's job. The indexers search their own data when the search head asks, but none of them coordinates the others (C). Forwarders (A) only send data in, and the license manager (D) does not route searches.
</details>

---

### Question 3
**Scenario:** A user runs `error NOT 403 OR 404` with no parentheses. Using Splunk's documented order of evaluation for the search command, which events come back?

A. Events with error that either do not contain 403 or do contain 404
B. Events with error that contain neither 403 nor 404 anywhere in the raw text
C. Events that contain 404, plus any events with error that do not contain 403
D. Events with error and 404 only, because NOT applies to everything after it

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** The search command evaluates parentheses first, then NOT, then OR, then AND. NOT applies only to the term right after it, so 403 is negated, then `NOT 403 OR 404` is grouped, then that group is ANDed with error. Option C wrongly evaluates AND before OR, and option D wrongly stretches NOT across the rest of the search.
</details>

---

### Question 4
**Scenario:** A new user types `index=web failed or denied` and expects events containing either word, but the results look far too narrow. What is the fix?

A. Put the two words in single quotes so Splunk reads the word between them as an operator
B. Replace the word with a pipe character, which Splunk uses to mean OR between search terms
C. Move the time range picker to All time, because OR searches only run over full history
D. Write the operator as OR in capital letters, because Boolean operators must be capitalized

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** Splunk's docs state that the logical operators must be capitalized, so a lowercase word is not read as OR, and terms with no operator between them are joined by an implied AND. The pipe (B) passes results to the next command; it is not OR. Quotes (A) and the time range (C) do not change how the operator is read.
</details>

---

### Question 5
**Scenario:** A report should cover the last seven full days, starting at midnight seven days ago and stopping at midnight today, so that today's partial data is left out. Which time modifiers do that?

A. `earliest=-7d latest=now`
B. `earliest=-7d@d latest=@d`
C. `earliest=@d latest=+7d@d`
D. `earliest=-1w latest=-1d`

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** The offset is applied first and the `@d` snap then rounds down to the start of the day, so `-7d@d` is midnight seven days ago and `@d` is midnight today. Option A starts at the current clock time seven days ago and includes today. Option C points into the future, and option D has no snap, so both edges fall at the current time of day.
</details>

---

### Question 6
**Scenario:** It is 15:45. A search uses `earliest=-h@h latest=now`. Where does the search window start?

A. 14:45, one hour before the current time, because the snap is ignored with latest=now
B. 15:00, the start of the current hour, because the snap rounds forward to the nearest hour
C. 14:00, because one hour is subtracted first and the snap then rounds down to the hour
D. 16:00, because the snap moves to the next full hour after the one-hour offset

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** Splunk applies the offset before the snap, and the snap always rounds down to the latest time that is not after the specified time. 15:45 minus one hour is 14:45, which snaps down to 14:00; the docs use this exact case. Snapping never rounds forward (B and D), and it is not ignored (A).
</details>

---

### Question 7
**Scenario:** A user sets the time range picker to Last 7 days, but the search string also contains `earliest=-24h`. Which time range does the search use?

A. Last 24 hours, because a time modifier in the search overrides the time range picker
B. Last 7 days, because the time range picker always takes precedence over the search text
C. Both, run as two separate searches whose results are merged on the Statistics tab
D. Neither, because Splunk rejects a search when the picker and the search text disagree

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** The Search Manual says a time range set in the search bar or a saved search overrides the range selected in the time range picker. Splunk does not run two searches (C) or reject the search (D). If only `earliest` is given, `latest` defaults to now.
</details>

---

### Question 8
**Scenario:** A user runs `index=web | stats count by status` in Smart mode. She wants to also browse the matching events and see discovered fields in the fields sidebar for this same search. Which search mode should she pick?

A. Fast, because it turns on field discovery for searches that contain transforming commands
B. Smart, after adding the word events to the search so the event list is generated as well
C. Real-time, because only real-time searches keep the raw events after a transforming command
D. Verbose, because it returns all the field and event data it can, even with transforming commands

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** Smart mode (the default) behaves like Fast when the search has transforming commands, so it skips the event list and field discovery. Verbose mode returns all the field and event data it possibly can, including the event list and timeline, even when the search has reporting commands. Fast (A) turns field discovery off, and real-time (C) is a time range type, not a search mode.
</details>

---

### Question 9
**Scenario:** An analyst runs an ad hoc search on Friday afternoon and wants a teammate to open the same results on Monday morning without rerunning it. What should she do with the job?

A. Nothing; ad hoc search jobs are kept for 30 days by default and are readable by everyone
B. Share the job, which extends its lifetime to 7 days and sets read permission to Everyone
C. Send the job to the background, which keeps its results for 24 hours after it finishes
D. Pause the job, because paused jobs never expire until the owner resumes or deletes them

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** An ad hoc search job has a default lifetime of 10 minutes, and sharing it extends the lifetime to 7 days and sets read permissions to Everyone. Sending a job to the background (C) lets it keep running while you leave the page, but does not give it a long lifetime. Option A overstates the default, and option D invents a pause rule.
</details>

---

### Question 10
**Scenario:** The events contain a field named `status`. A user searches `index=web Status=404` and gets no results, while a colleague's search with `status=404` works. Why?

A. Field values are case sensitive, so 404 must be written exactly as it appears in the raw event
B. The user's role cannot read the web index, which always shows as a case mismatch error
C. Searches that compare a number must use the `==` operator instead of a single equals sign
D. Field names are case sensitive, so `Status` and `status` are treated as different fields

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** The Search Tutorial states that field names are case sensitive, but field values are not. So `host=WEB01` matches web01, but `Status` is not the same field as `status`. A role without index access (B) would affect both users the same way and gives no case error, and `==` (C) is not needed in a plain search.
</details>

---

### Question 11
**Scenario:** Some events have a `Location` field and some do not have one at all. A user wants every event except those whose Location is "Calaveras Farms", including events that have no Location. Which search term does that?

A. `Location!="Calaveras Farms"`
B. `Location="*" NOT "Calaveras Farms"`
C. `NOT Location="Calaveras Farms"`
D. `Location!=* "Calaveras Farms"`

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** With NOT, every event is returned except those containing the value, and that includes events with no value in the field. With `!=` (A), only events that have a value in the field are returned, so events without a Location are dropped. Options B and D mix a field test with a free-text term and do not express the requirement.
</details>

---

### Question 12
**Scenario:** After a search, the fields sidebar lists `clientip` under Interesting Fields but does not list `referer_domain`, even though some events contain it. What decides whether a field appears as an interesting field?

A. The field must appear in at least 20% of the events in the results
B. The field must be one of the default fields added at index time
C. The field must have fewer than 100 distinct values in the results
D. The field must be named in the search string before the first pipe

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** Splunk's Search Tutorial defines interesting fields as fields that appear in at least 20% of the events. A field that appears in fewer events can still be found through All Fields. The number of distinct values (C) is shown beside each field name but does not decide the grouping, and default fields (B) are not the rule.
</details>

---

### Question 13
**Scenario:** A user wants the `action` field to appear under every event in the event list, next to host, source and sourcetype. What should she do?

A. Add `| table action` to the search, which keeps the event list and adds the column under each event
B. Click All Fields in the fields sidebar and select `action`, which adds it to the Selected Fields list
C. Switch the event list to Raw view, which shows every extracted field under each event by default
D. Rename the field with `| rename action AS sourcetype` so it is shown as one of the default fields

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** Selected Fields start with the default fields host, source and sourcetype, and the tutorial says to click All Fields in the fields sidebar to add more. The `table` command (A) returns a table of only the named fields rather than adding to the event list. Option D would overwrite the real sourcetype value, since renaming to an existing field name removes that field's data.
</details>

---

### Question 14
**Scenario:** A CSV-style log has a header line and every field is separated by a comma. An analyst opens the field extractor in Splunk Web to create fields from it. Which extraction method suits this data best?

A. Regular expression, because it is the only method that can rename the extracted fields
B. Delimiters, because it is designed for structured data with a common separator such as a comma
C. Regular expression, because delimited data cannot be sampled in the Select Sample step
D. Delimiters, because it works best for unstructured data where each event is laid out differently

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** The field extractor offers two methods. Splunk's docs say the delimiters method is designed for structured data where all fields are separated by a common delimiter, such as a comma or space, and the regular expression method works best with unstructured data. Option D reverses that, and both methods let you name fields, so A is wrong.
</details>

---

### Question 15
**Scenario:** A user writes `| eval tier=if(bytes>1000, 'large', 'small')` and finds `tier` is empty, though `bytes` has values. What is the problem?

A. The `eval` command cannot use comparisons, so the test must move into a `where` command first
B. The `if` function needs a fourth argument that names the field type of the result
C. The destination field must be created with `fields + tier` before `eval` can write to it
D. Literal strings in `eval` need double quotes; single quotes tell Splunk the text is a field name

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** The eval reference says a literal string must be surrounded by double quotation marks, while single quotation marks are for field names. Here `'large'` and `'small'` are read as fields that do not exist, so the result is empty. `eval` creates a new field when the name is new (C), and it supports comparisons (A).
</details>

---

### Question 16
**Scenario:** A search returns events with dozens of fields. The user wants to remove the fields `useragent` and `referer` from the results while keeping every other field. Which command does that?

A. `| fields - useragent, referer`
B. `| fields useragent, referer`
C. `| table - useragent, referer`
D. `| rename useragent, referer AS null`

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** With the minus sign, `fields` removes the listed fields. With no sign (B), the default is plus, which keeps only the listed fields and drops the rest. `table` (C) returns only the fields you name and has no minus form, and `rename` (D) only changes names.
</details>

---

### Question 17
**Scenario:** A user writes `| stats count by uri | rename count AS Hits Per Page` and gets an error. What is the fix?

A. Put the new name in single quotes, because `rename` reads double quotes as literal values
B. Use `=` instead of `AS`, because `rename` only accepts the equals sign between names
C. Enclose the new name in double quotes, because field names with spaces must be quoted
D. Run `rename` before `stats`, because `rename` cannot act on fields created by `stats`

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** The rename reference says field names with spaces must be enclosed in quotation marks, as in `rename count AS "Count of Events"`. The syntax pairs names with `AS` (B is wrong), and renaming a field created by `stats` is normal (D is wrong). After the rename, later commands must use the new name.
</details>

---

### Question 18
**Scenario:** A user runs `index=vpn | dedup user` to get one event per user. Some events have no `user` field. What happens to those events, and which event is kept for each user?

A. Events without `user` are kept as one group, and the oldest event for each user is kept
B. Events without `user` are dropped, and the first occurring event for each user is kept
C. Events without `user` are kept unchanged, and the last occurring event for each user is kept
D. Events without `user` cause an error, and a random event for each user is kept

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** The dedup reference says that without a number only the first occurring event is kept, and in a historical search the most recent events come first. `keepempty` defaults to false, so events where a listed field is null are dropped; set `keepempty=true` to retain them. No error is raised (D).
</details>

---

### Question 19
**Scenario:** A search ends with `| sort - bytes` and should return about 25,000 rows, but only 10,000 appear. How can the user get every row?

A. Add `limit=all` after the field name so `sort` stops truncating the output
B. Switch to Verbose mode, because Smart mode limits every sorted search to 10,000 rows
C. Replace the minus sign with `desc`, because descending sorts are capped and `desc` is not
D. Write `| sort 0 - bytes`, because zero removes the default limit of 10,000 results

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** The sort reference says that if no number is specified, the default limit of 10,000 is used, and zero returns every result (with a possible performance cost). `limit=all` (A) is not the syntax, and the search mode (B) does not change this cap. `desc` (C) reverses order but does not lift the limit.
</details>

---

### Question 20
**Scenario:** A slow search uses `index=app *timeout`. The analyst wants to keep the same intent but follow Splunk's guidance on wildcards. What is the best advice?

A. Move the wildcard to the end of a term where possible, because leading wildcards force a check of every string
B. Add more asterisks around the term, because extra wildcards let Splunk use its index more effectively
C. Replace the asterisk with a question mark, because Splunk's index handles single-character wildcards fastest
D. Keep the leading wildcard but switch to Fast mode, which removes the cost of leading wildcards

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** The Search Manual says the best way to use a wildcard is at the end of a term, such as `fail*`, and to avoid wildcards at the beginning of terms because every string must be checked. For a small set of known values it suggests listing them exactly, or using a lookup for a large list. Search mode (D) does not fix a leading wildcard.
</details>

---

### Question 21
**Scenario:** A manager asks for the most common values of `uri` in yesterday's web data, with the share of events each represents. The user runs `index=web | top uri`. What does the output contain by default?

A. Every distinct `uri` value with a count column, sorted from least to most common
B. The 20 most common `uri` values with a count column and no percentage column
C. The 10 most common `uri` values with count and percent columns
D. The single most common `uri` value with its count and its first and last time seen

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** The top reference gives a default limit of 10 and adds a count field and a percent field by default. Set `limit=0` to return all values, or `showperc=false` to drop the percent column. Option A describes neither the default limit nor the sort direction of `top`.
</details>

---

### Question 22
**Scenario:** A security analyst wants to find the five least frequent user agents in a week of proxy logs, since rare clients can point to unusual tools. Which search fits?

A. `index=proxy | top useragent limit=-5`
B. `index=proxy | rare useragent limit=5`
C. `index=proxy | stats min(useragent) limit=5`
D. `index=proxy | dedup useragent | head 5`

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** `rare` displays the least common values of a field, with count and percent columns, and `limit=5` keeps five. `top` (A) finds the most common values and does not accept a negative limit. `stats min()` (C) returns the lowest value, not the least frequent, and `dedup` with `head` (D) returns five arbitrary distinct values.
</details>

---

### Question 23
**Scenario:** A team lead asks how many different users logged in to the VPN yesterday, as a single number. Which search answers that?

A. `index=vpn action=login | stats count(user)`
B. `index=vpn action=login | stats list(user)`
C. `index=vpn action=login | top user limit=1`
D. `index=vpn action=login | stats dc(user)`

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** `dc` (distinct count) returns the number of distinct values of a field. `count(user)` (A) counts every event with a user value, so a user who logged in ten times is counted ten times. `top` (C) shows the most common user, and `list` (B) returns the values themselves rather than a number.
</details>

---

### Question 24
**Scenario:** For each host, an analyst wants one cell listing the distinct source types that host sent, without repeats and in a predictable sorted order. Which `stats` function fits?

A. `stats list(sourcetype) by host`, which removes repeats and sorts the values alphabetically
B. `stats dc(sourcetype) by host`, which lists each distinct source type once in sorted order
C. `stats count(sourcetype) by host`, which lists each source type with its number of events
D. `stats values(sourcetype) by host`, which returns the distinct values in lexicographical order

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** `values` returns the distinct values of a field as a multivalue entry, in lexicographical order. `list` (A) keeps values in the order of the events and returns at most the first 100. `dc` (B) and `count` (C) return numbers, not the values.
</details>

---

### Question 25
**Scenario:** A user runs `index=web | stats count by host | table host, status, count`. The `status` column is empty in every row, though the raw events all have a status. Why?

A. `table` cannot show more than two columns after `stats`, so the middle column is blanked
B. `status` is a default field that only appears in the Events tab, never on the Statistics tab
C. `stats` is a transforming command, and its output table holds only the `by` field and the count
D. The search ran in Fast mode, which hides every field that is not named in the first segment

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** `stats` is a transforming command: it turns the events into a statistics table, and the BY clause returns one row per distinct value of the `by` fields. Only the fields it outputs, here `host` and `count`, are available to later commands. `status` is not a default field (B), and `table` has no column limit (A).
</details>

---

### Question 26
**Scenario:** A user saves a search as a report. Colleagues who only have read access want to run it over different time periods without editing it. What should she do when saving?

A. Give every colleague write access, because only writers can change a report's time range
B. Schedule the report hourly, because scheduled reports always show a time range picker
C. Include the time range picker in the report, which lets readers rerun it over another range
D. Save it as an alert instead, because alerts let any viewer pick the time range at run time

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** The Reporting Manual says adding a time range picker lets users without write permission rerun the report over a different range; without it the report always uses the original search's range. Scheduling (B) does the opposite: the picker disappears from a scheduled report, which shows its last scheduled run. Write access (A) is more than they need.
</details>

---

### Question 27
**Scenario:** A user saves a report and tells her team it is ready, but nobody else can see it. What is the most likely reason?

A. New reports are private to their creator until permissions are changed to share them
B. Reports are hidden until they are added to at least one dashboard in the same app
C. Reports become visible to others only after they have been scheduled to run once
D. Reports are visible only to users who have the same default app set in their account

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** Splunk's Reporting Manual says any report you create is initially private and only available to you. She can share it with the app or with all apps and grant read or write per role; read lets a role see and run the report but not edit it. Dashboards (B), schedules (C) and default apps (D) do not control this.
</details>

---

### Question 28
**Scenario:** A report has a time range picker. The owner then schedules it to run every morning. What happens to the report's time range picker?

A. It disappears, and the report shows the results of its last scheduled run
B. It stays, and each scheduled run uses whatever range the last viewer picked
C. It stays, but only users with write permission can still change the range
D. It moves to the schedule dialog, where each run can be given its own range

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** The Reporting Manual says the time range picker is unavailable for scheduled reports, which always display the results returned by their last scheduled run; scheduling a report that has a picker makes it disappear. The schedule dialog sets one time range for every run, not a per-viewer choice.
</details>

---

### Question 29
**Scenario:** A user wants a pie chart of events by `status` on a dashboard. Her search is `index=web status=*`, and the Visualization tab has nothing useful to draw. What should she change?

A. Switch the event list to Table view, which converts raw events into chart-ready rows
B. Save the search as a dashboard panel first, because charts are only drawn on dashboards
C. Turn on report acceleration, because charts need precomputed summaries before drawing
D. Add a transforming command such as `| stats count by status` to build a results table

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** Charts depend on a transforming command, such as `stats`, `top`, `rare`, `chart` or `timechart`, turning raw events into a statistical table. `stats count by status` gives one category column and one value column, which a pie chart can draw. The event list view (A), saving to a dashboard (B) and acceleration (C) do not create that table.
</details>

---

### Question 30
**Scenario:** Events already have a `department` field for most users. A lookup maps `user` to `department`. The team wants the lookup to fill `department` only where an event lacks it, without replacing existing values. Which clause should they use?

A. `| lookup user_dept user OUTPUT department`
B. `| lookup user_dept user OUTPUTNEW department`
C. `| lookup user_dept user AS department`
D. `| inputlookup user_dept OUTPUTNEW department`

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** With OUTPUTNEW, the lookup is not performed for events in which the output fields already exist. With OUTPUT (A), the lookup fields overwrite existing fields. Option C maps the lookup's `user` column to an event field called department, which is wrong, and `inputlookup` (D) reads a lookup's contents as results rather than enriching events.
</details>

---

### Question 31
**Scenario:** A team adds `| lookup port_services dest_port OUTPUT service` to every firewall search and keeps forgetting it. They want `service` to appear on firewall events with no lookup command typed. What should they configure?

A. An automatic lookup in Settings > Lookups, applied to the firewall source type
B. A scheduled report that runs the lookup every hour and stores the results
C. An `outputlookup` search that writes the service names into the raw events
D. A field alias that renames `dest_port` to `service` for the firewall source type

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** Under Settings > Lookups, Automatic lookups, you add a new one and select a host, source or source type to apply it to. The lookup then runs at search time on matching events, so the output fields appear without a `lookup` command. A field alias (D) only renames a field and adds no values from the table.
</details>

---

### Question 32
**Scenario:** A scheduled alert checks for disk errors every five minutes. When a disk fails, the team gets an email every five minutes for hours. They want one email and then quiet for an hour. What should they set?

A. Change the alert type to real-time, which sends only one email per incident
B. Set the trigger condition to Number of Results is less than 1
C. Turn on throttling to suppress triggering for one hour after it fires
D. Lower the search time range to one minute so fewer results match

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** The Alerting Manual says to use throttling to suppress alert triggering for a specific time period, which is the cure for repeated firings. For per-result alerts you can also suppress results with the same field values, such as one host. Real-time (A) usually fires more, and a narrower range (D) can miss errors.
</details>

---

### Question 33
**Scenario:** A scheduled alert returns one row for each host whose error count crossed a threshold. The team wants a separate notification for each of those hosts, not one notification for the whole set. Which trigger setting fits?

A. Trigger once, which sends one notification per row as long as each row has a host field
B. Trigger for each result, which fires one time for every matching result in the search
C. Trigger once with throttling turned off, which repeats the action once for every row
D. Trigger for each result, but only when the alert type is changed to real-time first

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** The Alerting Manual describes triggering the alert once each time results match the condition, or one time for every matching result. Per-result triggering on scheduled alerts does not require real-time (D). Trigger once (A and C) acts one time for the whole result set, whatever the throttle setting.
</details>

---

## Scoring guide

- **29-33 (88%+):** Strong. Schedule the exam.
- **23-28 (70-87%):** Solid. Re-read the notes for the domains you missed, then schedule.
- **Under 23 (under 70%):** Re-read the [notes](../../exams/splunk/core-user/notes/) and try again in a week.

Splunk Core Certified User: 60 questions in 60 minutes (including 3 minutes for the exam agreement). Splunk does not publish a passing score. Basic searching, fields and the search language together are 57% of the blueprint.

## Sources

- **[📖 Splunk Core Certified User test blueprint (PDF)](https://www.splunk.com/en_us/pdfs/training/splunk-test-blueprint-user.pdf)** - domains and weights (rechecked 2026-11-30)
- **[📖 Search Manual: Boolean expressions](https://help.splunk.com/en/splunk-enterprise/search/search-manual/9.4/expressions-and-predicates/boolean-expressions-with-logical-operators)** - order of evaluation and capitalized operators
- **[📖 Search Manual: Difference between != and NOT](https://help.splunk.com/en/splunk-enterprise/search/search-manual/10.2/expressions-and-predicates/difference-between-and-not)** - missing-field behavior
- **[📖 Search Manual: Specify time modifiers](https://help.splunk.com/en/splunk-enterprise/search/search-manual/10.2/specify-time-ranges/specify-time-modifiers-in-your-search)** - earliest, latest, snap-to and picker precedence
- **[📖 Search Manual: Search modes](https://help.splunk.com/en/splunk-enterprise/search/search-manual/10.2/use-the-search-app/search-modes)** - Fast, Smart and Verbose
- **[📖 Search Manual: About jobs and job management](https://help.splunk.com/en/splunk-enterprise/search/search-manual/10.2/manage-jobs)** - job lifetimes and sharing
- **[📖 Search Manual: Wildcards](https://help.splunk.com/en/splunk-enterprise/search/search-manual/9.4/search-primer/wildcards)** - where to put wildcards
- **[📖 Search Tutorial: Use fields to search](https://help.splunk.com/en/splunk-enterprise/search/search-tutorial/10.2/part-4-searching-the-tutorial-data/use-fields-to-search)** - case rules, interesting and selected fields
- **[📖 Search Reference: top](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/search-commands/top)** - and the `rare`, `stats`, `dedup`, `sort`, `fields`, `rename`, `table`, `eval`, `lookup` and `inputlookup` pages beside it
- **[📖 Search Reference: Multivalue stats functions](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.2/statistical-and-charting-functions/multivalue-stats-and-chart-functions)** - `values` and `list`
- **[📖 Knowledge Management Manual: Build field extractions with the field extractor](https://help.splunk.com/en/splunk-enterprise/manage-knowledge-objects/knowledge-management-manual/10.2/use-the-field-extractor-in-splunk-web)** - regular expression and delimiters methods
- **[📖 Reporting Manual: Create and edit reports](https://help.splunk.com/en/splunk-enterprise/create-dashboards-and-reports/reporting-manual/10.2/report-management)** - time range picker and scheduled reports
- **[📖 Alerting Manual: Throttle alerts](https://help.splunk.com/en/splunk-enterprise/alert-and-respond/alerting-manual/10.2/manage-alert-trigger-conditions-and-throttling/throttle-alerts)** - suppressing repeat triggers
