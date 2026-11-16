# Sprint 8 Retrospective: Team 5, TaxiScope NYC

**Sprint:** Nov 9 – Nov 16, 2026

<b>Sprint goal:</b> Deliver Epic 4, Ride-Sharing & Messaging (US30–US38): display names, posting a shared ride, finding rides on my route, showing interest, accepting or declining riders, editing or closing a post, messaging, My rides and reporting a post or message.<br>
<b>Outcome:</b> All nine Epic 4 stories (US30–US38) are merged and released to Production (#111). 1,167 Django and 190 JavaScript tests pass, with 100% coverage. The testing party prep doc and the test accounts are ready.<br>
<b>Sprint assessment:</b> Goal achieved. Epic 4 is delivered on Production.

<table>
<tr>
<th width="50%">WHAT WAS GOOD</th>
<th width="50%">WHAT WAS BAD</th>
</tr>
<tr>
<td valign="top">
<ul>
<li><b>All of Epic 4 delivered.</b> US30 (#102), US31 (#103), US32 (#104), US33 (#105), US34 (#106), US35 (#107), US36 (#108), US37 (#109) and US38 (#110) were reviewed, merged and released.<br><i>Keep doing: follow the story dependency order from the epic breakdown.</i></li>
<li><b>Stacked pull requests worked this time.</b> US33 was stacked on US32 and US35 on US34. Each pair merged bottom up and was retargeted to develop, so last sprint's stacking problem did not repeat.<br><i>Keep doing: merge a stack from the bottom up and retarget before merging.</i></li>
<li><b>Choices written down for the PO.</b> Every pull request listed the choices the story left open, and they were recorded in docs/decisions.md and the High Level Design.<br><i>Keep doing: list open choices in the pull request.</i></li>
<li><b>Privacy built in.</b> Riders only ever see display names, never emails. Notes and messages warn against sharing contact details, and posts, conversations and owner actions return 404 to anyone else.</li>
</ul>
</td>
<td valign="top">
<ul>
<li><b>Travis CI builds failed for a while.</b> The pipeline was blocked by a Travis problem outside our code. We contacted the professor and Travis support, and builds pass again.<br><i>Change: report a CI outage on the first day and keep testing locally meanwhile.</i></li>
<li><b>Merges bunched at the end again.</b> Five of the nine stories merged on Nov 15–16, and the release followed the same day. That left little time to test the whole epic together on Integration.<br><i>Change: set a merge cut-off two days before the demo.</i></li>
<li><b>Coverage fix after the stories merged.</b> A separate pull request (#112) was needed to bring coverage back to 100% before the release.<br><i>Change: run coverage locally before opening each pull request.</i></li>
<li><b>Issues not closed by their pull requests.</b> "Closes #N" only works on the default branch, so the Epic 4 issues stayed open after merging into develop.<br><i>Change: close issues by hand on ZenHub after each merge.</i></li>
</ul>
</td>
</tr>
<tr>
<th>IDEAS</th>
<th>TO-DO Next Sprint</th>
</tr>
<tr>
<td valign="top">
<ul>
<li><b>Email or in-app alerts</b> when a rider is accepted or gets a new message, so riders don't have to keep checking My rides.</li>
<li><b>Rider ratings after a shared ride</b>, to build trust between riders.</li>
</ul>
</td>
<td valign="top">
<ul>
<li><b>Epic 5, Admin & Data Management (US39–US48, 23 points):</b> staff-only admin access, import history, editable cleaning rules, zone names and adjacency, reviewing held fare reports, moderating reported posts and messages, suspending or restricting accounts, and a data-quality dashboard. After US39, the data stories (US40–US43) and the moderation stories (US44–US47) can be built in parallel.</li>
<li><b>Fix the bugs found at the testing party.</b></li>
<li><b>Give Integration its own database</b>, and potentially turn on HTTPS (carried over from Sprint 7).</li>
</ul>
</td>
</tr>
</table>
