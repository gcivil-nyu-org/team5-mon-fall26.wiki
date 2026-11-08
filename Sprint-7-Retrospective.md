# Sprint 7 Retrospective: Team 5, TaxiScope NYC

**Sprint:** Nov 2 – Nov 9, 2026

<b>Sprint goal:</b> Deliver Epic 3, Compare Taxi vs. Rideshare (US22–US29): compare two zones, saved comparisons, fare reports, the community fare summary, the rideshare data import, the taxi vs. rideshare comparison and the surge-pricing overlay.<br>
<b>Outcome:</b> All eight Epic 3 stories (US22–US29) are merged and live on Integration and Production. US27's rideshare statistics (Uber/Lyft, March–May 2026, about 61M trips kept, 4.5M route cells) are loaded into the AWS database. 854 Django and 166 JavaScript tests pass, with 100% coverage.<br>
<b>Sprint assessment:</b> Goal achieved. Epic 3 is delivered on Production.

<table>
<tr>
<th width="50%">WHAT WAS GOOD</th>
<th width="50%">WHAT WAS BAD</th>
</tr>
<tr>
<td valign="top">
<ul>
<li><b>All of Epic 3 delivered as planned.</b> Every planned story was completed, reviewed, merged and deployed: US22 (#77), US23 (#78), US24 (#79), US25 (#80), US26 (#81), US27 (#86–#88), US28 (#89) and US29 (#90).<br><i>Keep doing: plan around the dependency chain so later stories can start as soon as their base merges.</i></li>
<li><b>A large story split into small pieces.</b> US27 was delivered as four sub-issues (#82–#85) in three stacked pull requests (#86–#88), each small enough to review. The rideshare statistics were loaded into the AWS database through a short, controlled access window.<br><i>Keep doing: split big enabler stories into sub-issues with one pull request each.</i></li>
<li><b>Reviews tested the real behavior.</b> Reviewers ran the branches locally against the real data and checked each acceptance criterion before approving. Decisions were recorded in docs/decisions.md as each story was built.<br><i>Keep doing: test against the acceptance criteria in every review.</i></li>
<li><b>CI fully restored.</b> Sprint 6's open item is resolved: after the Travis CI outage on Nov 1–2, the main build was triggered by hand and the main Coveralls badge was restored. Since then, the Travis and Coveralls badges for develop and main stayed green and working for the whole sprint.<br><i>Keep doing: treat a broken build or badge as the first thing to fix.</i></li>
<li><b>Tests kept pace with the features.</b> The suite grew from 553 Django and 86 JavaScript tests to 854 and 166, and coverage stayed at 100%.</li>
</ul>
</td>
<td valign="top">
<ul>
<li><b>Merges bunched at the end.</b> Half of the sprint's pull requests (5 of 10) merged on Nov 8, the last day of work, which left little time to test everything together on Integration before the release.<br><i>Change: merge stories as they finish, so the whole app can be tested together on Integration well before the release.</i></li>
<li><b>Stacked and parallel branches collided.</b> Two US27 pull requests were merged into their parent branches after the parent had already merged, so their code reached develop through the US28 pull request. US28 and US29 also added to the end of the same files, which caused merge conflicts.<br><i>Change: merge a stack from the bottom up, retarget each pull request to develop before merging, and agree an order for stories that touch the same files.</i></li>
<li><b>Integration and Production share one database.</b> A migration or data load for Integration changes Production's data at the same time.<br><i>Change: give Integration its own database.</i></li>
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
<li><b>Uber and Lyft shown separately:</b> the combined average is mostly Uber, so splitting the two would give riders a fairer comparison.</li>
<li><b>Regular data refresh:</b> import new monthly TLC files on a schedule so the statistics stay current.</li>
<li><b>One shared header and filter bar:</b> the map and compare pages repeat the same header and filter code; sharing it would keep them consistent.</li>
</ul>
</td>
<td valign="top">
<ul>
<li><b>Turn on HTTPS</b> for the Integration and Production sites, now that sign-in is live.</li>
<li><b>Give Integration its own database,</b> separate from Production.</li>
<li><b>Confirm the surge rule</b> (fare per mile at least 1.25 times the zone's typical hour) with the Product Owner, and check how many hours it marks on the real data.</li>
</ul>
</td>
</tr>
</table>
