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
&nbsp;&nbsp;&nbsp;&nbsp;position: (final, semifinal),<br>
}<br>
<br>
Array [16 teams]: fill with a random<br>
<br>
function playMatch ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;gets a random value of goals between 0 and 5 and assigns the points<br>
&nbsp;&nbsp;&nbsp;&nbsp;must count total of goals between all the matches<br>
&nbsp;&nbsp;&nbsp;&nbsp;if it's the first match day, play until tie-breaker (repeat random 0-5 until they are different)<br>
<br>
function orderList ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;go over the array ordering the teams according to it's points<br>
&nbsp;&nbsp;&nbsp;&nbsp;if there's a tie, goals are the tie-breaker<br>
&nbsp;&nbsp;&nbsp;&nbsp;if there's a tie, name is the tie-breaker<br>
<br>
function nextMatchDay ()<br>
&nbsp;&nbsp;&nbsp;&nbsp;go over the Array doing matchDay++<br>