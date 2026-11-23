# Sprint 9 Retrospective: Team 5, TaxiScope NYC

**Sprint:** Nov 16 – Nov 23, 2026

**Sprint goal:** Deliver Epic 5, Admin & Data Management (US39–US48, 23 points): staff-only admin access, import history, editable cleaning rules, zone names and adjacency, reviewing held fare reports, moderating reported posts and messages, suspending or restricting accounts, and a data-quality dashboard.<br>
**Outcome:** All ten Epic 5 stories (US39–US48) are reviewed and merged into develop. 1,452 Django and 190 JavaScript tests pass, with 100% coverage. The release pull request from develop to main was opened on Nov 23.<br>
**Sprint assessment:** Goal achieved on develop. The release to Production is the last step.

<table>
<tr><th width="50%">WHAT WAS GOOD</th><th width="50%">WHAT WAS BAD</th></tr>
<tr>
<td valign="top">
<ul>
<li><strong>All of Epic 5 built and merged.</strong> US39 (#128), US40 (#129), US41 (#133), US42 (#134), US43 (#138), US44 (#139), US45 (#147), US46 (#148), US47 (#155) and US48 (#156) were reviewed and merged into develop.<br><em>Keep doing: follow the story dependency order from the epic breakdown.</em></li>
<li><strong>Parallel work after US39 paid off.</strong> Once admin access was in, the data stories (US40–US43) and the moderation stories (US44–US46) were built side by side, and six stories merged by Nov 19.<br><em>Keep doing: split an epic into independent tracks after the shared base story.</em></li>
<li><strong>Reviews caught real problems before merge.</strong> Examples: a restriction notice repeated on every Find Rides card, mixed time zones in account history, one warning per account for a bad date, and zones 264 and 265 always listed as "zones with no trips". All were fixed with tests before approval.<br><em>Keep doing: give concrete, line-level review comments with a suggested fix.</em></li>
<li><strong>Choices written down for the PO.</strong> Open choices were recorded in docs/decisions.md, for example which features stay allowed while an account is restricted.<br><em>Keep doing: list open choices in the pull request.</em></li>
</ul>
</td>
<td valign="top">
<ul>
<li><strong>Late merges again.</strong> US45 and US46 were written on Nov 19 but merged on Nov 22, and US47 and US48 were opened and merged on Nov 22, the night before the sprint ended.<br><em>Change: keep the merge cut-off two days before the demo, and review waiting pull requests daily.</em></li>
<li><strong>Flaky test on Travis.</strong> A test expected "Your shared rides" in a fixed order, but posts with the same departure time came back in a different order on Travis's PostgreSQL. Two people fixed it separately, so the same fix landed twice.<br><em>Change: always order query results explicitly, and post in the team chat before fixing a shared failure.</em></li>
<li><strong>Stacked pull request opened against main.</strong> US48 was stacked on US47, and its pull request first targeted main instead of develop.<br><em>Change: check the base branch when opening every pull request.</em></li>
<li><strong>Merge conflict at review time.</strong> US47's branch fell behind develop and conflicted in rides/views.py.<br><em>Change: merge develop into a branch before asking for review.</em></li>
<li><strong>Issues still open after merging.</strong> Last sprint's fix (closing issues by hand on ZenHub) wasn't done, so Epic 5 showed 20% complete.<br><em>Change: close the issue on ZenHub as part of merging, or rely on "Closes #N" in the release pull request.</em></li>
</ul>
</td>
</tr>
<tr><th>IDEAS</th><th>TO-DO Next Sprint</th></tr>
<tr>
<td valign="top">
<ul>
<li>Email riders when their account is restricted, suspended or restored, not only show a notice on the site.</li>
<li>Alert staff automatically when the data-quality dashboard flags a change of more than 2 points.</li>
<li>An admin activity log showing who changed cleaning rules, zones or accounts, and when.</li>
</ul>
</td>
<td valign="top">
<ul>
<li>Fix the 13 testing-party issues from the triage plan (17 points), split by area across all five of us; merge #126 and #125 first.</li>
<li>Reply to and close the 9 issues that need no code fix, after checking #144 (change password) on Production.</li>
<li>PO to answer the open questions: Uber/Lyft quote checks (#140), the phone check (#150), the post limit (#135) and restricted accounts (US47).</li>
<li>Give Integration its own database, and potentially turn on HTTPS (carried over from Sprint 7).</li>
</ul>
</td>
</tr>
</table>