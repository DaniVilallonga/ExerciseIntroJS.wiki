# Welcome to the Exercise IntroJS wiki!
<br><br>
## Initial thoughts of the project
<br>
Object team{<br>
&nbsp;&nbsp;&nbsp;&nbsp;name: country,<br>
&nbsp;&nbsp;&nbsp;&nbsp;totalGoals: N,<br>
&nbsp;&nbsp;&nbsp;&nbsp;matchGoals: 0-5,<br>
&nbsp;&nbsp;&nbsp;&nbsp;matchDay: 0-X,<br>
&nbsp;&nbsp;&nbsp;&nbsp;group: 1-4,<br>
&nbsp;&nbsp;&nbsp;&nbsp;position: (1-4), controls the team's position on their group (in points and general classification)<br>
}<br>
<br>
function fillUp()<br>
&nbsp;&nbsp;&nbsp;&nbsp;fill up 4 Arrays [4 teams each] with teams in random positions and random groups<br>
<br>
function playMatch ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;gets a random value of goals between 0 and 5 and assigns the points<br>
&nbsp;&nbsp;&nbsp;&nbsp;must count total of goals between all the matches<br>
&nbsp;&nbsp;&nbsp;&nbsp;if it's the first day, iterate each team to match the rest<br>
&nbsp;&nbsp;&nbsp;&nbsp;if it's the second or more match day, play until tie-breaker (repeat random 0-5 until they are different)<br>
<br>
function orderList ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;go over the array ordering the teams according to it's points<br>
&nbsp;&nbsp;&nbsp;&nbsp;if there's a tie, goals are the tie-breaker<br>
&nbsp;&nbsp;&nbsp;&nbsp;if there's a tie, name is the tie-breaker<br>
<br>
function nextMatchDay ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;go over the Arrays doing matchDay++ to move from classification to playoffs, to semis and finals<br>
<br>

### Step by Step<br>

fillUp()<br>
<br>
List of group<br>
Matches of the first day<br>
Matches of the second day<br>
Matches of the third day<br>
*Repeat for each group*<br>
<br>
Start of Euro Women's Cup<br>
Group A - Day 1<br>
playMatch()+show result<br>
*Repeat for all matches of the group*<br>
<br>
Show grid with teams, points and goals of the first day.<br>
*Repeat with all groups*<br>
**Repeat with the rest of days**<br>
<br>





















