# Welcome to the Exercise IntroJS wiki!
<br><br>
## Initial thoughts of the project
<br>
Class team{<br>
&nbsp;&nbsp;&nbsp;&nbsp;team: country,<br>
&nbsp;&nbsp;&nbsp;&nbsp;totalGoals: N,<br>
&nbsp;&nbsp;&nbsp;&nbsp;matchGoals: 0-5,<br>
&nbsp;&nbsp;&nbsp;&nbsp;teamPoints: Y,<br>
&nbsp;&nbsp;&nbsp;&nbsp;matchDay: 0-X,<br>
&nbsp;&nbsp;&nbsp;&nbsp;group: 1-4,<br>
&nbsp;&nbsp;&nbsp;&nbsp;position: (1-4), controls the team's position on their group (in points and general classification)<br>
}<br>
<br>
object matchResults {<br>
&nbsp;&nbsp;&nbsp;&nbsp;team: ,<br>
&nbsp;&nbsp;&nbsp;&nbsp;score: ,<br>
&nbsp;&nbsp;&nbsp;&nbsp;myGoals: ,<br>
&nbsp;&nbsp;&nbsp;&nbsp;theirGoals: ,<br>
&nbsp;&nbsp;&nbsp;&nbsp;difference: ,<br>
<br>
function fillUp()<br>
&nbsp;&nbsp;&nbsp;&nbsp;fill up 4 Arrays [4 teams each] with teams in random positions and random groups<br>
<br>
function playMatch ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;gets a random value of goals between 0 and 5 and assigns the points<br>
&nbsp;&nbsp;&nbsp;&nbsp;must add the total of goals at the end of a match<br>
&nbsp;&nbsp;&nbsp;&nbsp;if it's the first day, iterate each team to match the rest<br>
&nbsp;&nbsp;&nbsp;&nbsp;if it's the second or more match day, play until tie-breaker (repeat random 0-5 until they are different)
&nbsp;&nbsp;&nbsp;&nbsp;if it's the first day call resultsTableSetup()<br>
<br>
function orderList ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;go over the array ordering the teams according to it's points<br>
&nbsp;&nbsp;&nbsp;&nbsp;if there's a point tie, goals are the tie-breaker<br>
&nbsp;&nbsp;&nbsp;&nbsp;if there's a goal tie, name is the tie-breaker<br>
<br>
function nextMatchDay ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;go over the Arrays doing matchDay++ to move from classification to playoffs, to semis and finals<br>
<br>
function resultsTableSetup (team, teamPoints, totalGoals)<br>
&nbsp;&nbsp;&nbsp;&nbsp;create an instance of matchResults{}
&nbsp;&nbsp;&nbsp;&nbsp;calculate the difference in goals
&nbsp;&nbsp;&nbsp;&nbsp;show the table<br>
<br>
<br>
## Step by Step<br>

fillUp()<br>
<br>
List of group<br>
Matches of the first day+show results<br>
Matches of the second day+show results<br>
Matches of the third day+show results<br>
*Repeat for each group*<br>
<br>
Start of Euro Women's Cup<br>
Group A - Day 1<br>
playMatch()<br>
resultsTableSetup()<br>
*Repeat for all matches of the group*<br>
<br>
Show grid with teams, points and goals of the first day.<br>
*Repeat with all groups*<br>
*Repeat with the rest of days*<br>
<br>
<br>
**Srtart of the elimination phase**<br>
Classified teams<br>
Quarter of finals<br>
playMatch() + show result<br>
*Repeat with all matches*<br>
*Repeat with semifinals*<br>
*Repeat with 3rd and 4th*<br>
*Repeat with 1st and 2nd*<br>
Show the winner



















