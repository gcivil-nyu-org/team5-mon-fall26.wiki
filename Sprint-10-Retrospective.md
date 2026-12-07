# Sprint 10 Retrospective: Team 5, TaxiScope NYC

**Sprint:** Nov 24 – Dec 7, 2026

**Sprint goal:** Address and close the relevant issues from the Testing Party. The triage plan committed to 13 issues (17 points) split by area across all five of us, with #135 as stretch.<br>
**Outcome:** All 13 committed fixes and the stretch fix #135 are reviewed and merged (18 points): #125, #126, #127, #130, #135, #140, #141, #143, #146, #149, #150, #151, #152 and #153. The other external issues needing no code change were closed as not planned. 1,545 Django and 207 JavaScript tests, with 100% coverage. Release PR #173 merged develop into main on Dec 7, and the fixes are live on Production.<br>
**Sprint assessment:** Goal achieved and released to Production.

<table>
<tr><th width="50%">WHAT WAS GOOD</th><th width="50%">WHAT WAS BAD</th></tr>
<tr>
<td valign="top">
<ul>
<li><strong>Triage before code.</strong> Every external issue was checked against develop on Nov 23 and sorted into valid issues and ones needing no code fix, then estimated and split by area (map, header, ride state, text checks, reports and dates).<br><em>Keep doing: write a triage plan before the first fix of a bug-fix Sprint.</em></li>
<li><strong>Parallel work without conflicts.</strong> The plan listed which fixes touched the same files (for example #126 before #150 and #149, #125 before #130), so all five of us started on the same day and the shared files merged in order.<br><em>Keep doing: name the file-level waits in the plan, and merge the fix that unblocks others first.</em></li>
<li><strong>A failing test first.</strong> Each fix added tests that reproduce the bug and fail on develop before the fix, e.g. #152's line-break tests and #143's hover tests. Coverage stayed at 100%.<br><em>Keep doing: say in the PR which new tests fail on develop.</em></li>
<li><strong>Reviews caught real problems.</strong> Teammates reviewed every pull request, and the reviews found problems the author missed: on #141, names like "ADMINteam" still get through; on #150, normal notes like "Leaving @ JFK. Me and my sister" are refused as an email. On #130 the reviewer tested by hand that the #143 hover fix still worked.<br><em>Keep doing: give concrete review comments with an example input.</em></li>
<li><strong>Choices written down for the PO.</strong> Each fix has a section in docs/decisions.md, and open choices (#135 counting full posts, #150 strictness of the contact check) are marked "PO to confirm".<br><em>Keep doing: list open choices in the pull request and in docs/decisions.md.</em></li>
</ul>
</td>
<td valign="top">
<ul>
<li><strong>Late merges again.</strong> #146, #135 and #150 were merged on Dec 7, and the release to Production happened the same day as the demo.<br><em>Change: keep a merge cut-off two days before the demo, and release to Production right after the last merge.</em></li>
<li><strong>Issues not closed on merge.</strong> "Closes #N" only works on main, so the fixed issues stayed open until they were closed by hand on Dec 7, and #150 was missed at first. This repeats a Sprint 9 point.<br><em>Change: close the issue by hand as part of merging into develop.</em></li>
<li><strong>ZenHub not updated.</strong> The bug issues stayed in New Issues without estimates, so the ZenHub Sprint shows no forecast or closed points; the points live only in the triage plan.<br><em>Change: add the committed issues to the ZenHub Sprint with their estimates at planning.</em></li>
<li><strong>Not-planned issues closed without a reply.</strong> The plan said to reply and then close, but the issues were closed with no comment, so the reporting teams can't see why.<br><em>Change: post the reason as a comment before closing.</em></li>
<li><strong>Docs conflicts between parallel PRs.</strong> #171 and #172 both added to the end of docs/decisions.md and the top of docs/progress.md, so the second merge needed a docs-only rebase.<br><em>Change: merge develop into a branch before asking for review.</em></li>
</ul>
</td>
</tr>
<tr><th>IDEAS</th><th>TO-DO Next Sprint</th></tr>
<tr>
<td valign="top">
<ul>
<li>Warn when the next day-plan leg leaves before the previous one is expected to arrive (#132).</li>
<li>Highlight the chosen day and hour in the map page's heatmap, as Compare does (#145).</li>
<li>Check the phone layout on a real phone, not only in DevTools.</li>
</ul>
</td>
<td valign="top">
<ul>
<li>Prepare the finals</li>
<li>Complete the Final 360 Team Evaluation.</li>
</ul>
</td>
</tr>
</table>
