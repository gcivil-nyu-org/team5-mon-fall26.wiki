# Sprint 6 Retrospective: Team 5, TaxiScope NYC

**Sprint:** Oct 26 – Nov 2, 2026

<b>Sprint goal:</b> Refactor and unit-test the code, reach 85%+ coverage, add CI/CD to the team repository, and deliver Epic 2 (Personalize &amp; Plan Trips).<br>
<b>Outcome:</b> All 12 Epic 2 stories (US10–US21) are merged and live on Production. Travis CI checks every push and deploys develop → Integration and main → Production. 553 Django and 86 JavaScript tests pass.<br>
<b>Sprint assessment:</b> Goal achieved. Epic 2 is delivered on Production with CI/CD running; restoring the Coveralls badge is the one item still open.

<table>
<tr>
<th width="50%">WHAT WAS GOOD</th>
<th width="50%">WHAT WAS BAD</th>
</tr>
<tr>
<td valign="top">
<ul>
<li><b>Highest delivery so far.</b> All 12 Epic 2 stories were completed, reviewed, merged and deployed, double the six stories of the previous sprint. Each developer owned three stories end to end, so more work moved in parallel.<br><i>Keep doing: complete ownership of the user story by each teammate.</i></li>
<li><b>Work split by dependencies.</b> Stories were assigned in the order they depend on each other: accounts (US10–US12) → saved routes and Leave by (US13–US15) → cheapest hour, saved plans and adjacent zones (US16–US18) → cheaper nearby pickup, day plans and calendar export (US19–US21). Each teammate built on merged work instead of waiting for unfinished code.<br><i>Keep doing: plan the split around the dependency chain at sprint planning.</i></li>
<li><b>Smooth teamwork and hand-offs.</b> No story was blocked and no two implementations conflicted. Every pull request was reviewed and merged by a teammate, and the notes in docs/progress.md and docs/decisions.md let the next person pick up where the last one stopped.<br><i>Keep doing: hand off through the shared docs and review each other's pull requests promptly.</i></li>
<li><b>CI/CD in place from the start.</b> Travis CI began running black, flake8 and the Django and JavaScript tests on every push, with Coveralls for coverage, automatic deploys (develop → Integration, main → Production) and a daily build of main. Every Epic 2 pull request passed these checks before merging.<br><i>Keep doing: keep main green and treat a failing build as the first thing to fix.</i></li>
<li><b>Tests grew with every feature.</b> The suite grew from 225 Django and 7 JavaScript tests to 553 and 86.</li>
</ul>
</td>
<td valign="top">
<ul>
<li><b>Features feel separate on the map.</b> Each story was built on its own, so each feature added its own panel. Everything works, but together the page is getting crowded and doesn't yet feel like one smooth flow for the rider.<br><i>Change: review the layout of all features so far and polish them as one experience.</i></li>
<li><b>Little testing of the full journey.</b> Each story was tested on its own, but the complete path, from signing up to planning a day, wasn't tested as a whole until the end of the sprint.<br><i>Change: test the whole app together on Integration each time a story merges.</i></li>
<li><b>Account pages are only basic.</b> Sign in and sign up are plain forms, a forgotten password cannot be reset, and My account offers only Change password and Delete. The features work, but the experience is not yet polished.<br><i>Change: plan account improvements as their own user stories.</i></li>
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
<li><b>Better sign in and sign up pages:</b> match the map's styling, show the password rules up front, show clear errors next to each field, and link the two pages to each other.</li>
<li><b>Password reset by email:</b> a "Forgot password?" link that emails a reset link, sent through Amazon SES on AWS.</li>
<li><b>User profile page:</b> a display name, a home zone and a default day and time, plus one place to see saved routes, plans and day plans.</li>
</ul>
</td>
<td valign="top">
<ul>
<li><b>Polish the overall layout</b> so all Epic 1 and Epic 2 features fit together on the map page.</li>
<li><b>Write the account-improvement stories</b> (sign in and sign up pages, password reset, user profile) and estimate them at sprint planning. See which sprint we wish to work on it.</li>
<li><b>Start Epic 3, Compare Taxi vs. Rideshare,</b> beginning with US22–US26: compare two zones, saved comparisons, fare reports and the community fare summary.</li>
</ul>
</td>
</tr>
</table>