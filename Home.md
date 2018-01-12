# Simulation of NBA Games

This project will simulate National Basketball Association (NBA) games for the purpose of
predicting the outcomes of real world games. Each game will be repeated 1000 times to
approximate the chance of a particular team winning a match. Predictions will be compared to
Las Vegas odds, FiveThirtyEight, and home court advantage results. Home court advantage
will be used as the baseline for our simulations since historically it predicts winners 60% of the
time. Simulations will use the latest data available, obtaining
real world updated data before each day’s simulation. As a secondary indicator of successful
approximations of game outcomes each game’s spread will be compared to the Las Vegas
spread and the FiveThirtyEight spread. The spread is the number of points a team is predicted
to win by. For example, if the home team is predicted to win by 2 points, then the spread is -2.

# Data Collection 
Team and player data will be gathered from stats.nba.com. This is a freely accessible website hosted by the NBA. This site contains a rich set of information, such as the exact location of every shot for every game. Unfortunately, this site does not have a public API, so scripts will be devised for data scrapping. Once that data is gathered it will be transformed into data that will allow us to easily calculate various probability distributions. Below is a list of collected data.  

* Team Rosters: The team rosters for each of the 30 teams in the NBA. Of particular
importance is the player ID used to store each player’s statistics.
* Player Shooting Log: A record of every shot taken by each player during 2017-2018
regular season. This includes:
   * Made or missed shots.
   * Whether a shot is for 2 points or 3 points.
   * Location on the court.
* Team Per 100 Possession Averages: Contain the averages for the 2017-2018 regular
season. This includes turnovers, offensive rebounds, field goal attempts, and blocked
field goal attempts per 100 possessions.

Each record obtained is saved in comma-separated values (csv) files and stored to the local hard
drive.

# Data Selection
While there is a vast amount of information being tracked for each game in the NBA, only a few
factors where used for our simulations: 100 possessions per team, player shot selection, player
field goal percentages, team turnovers, team blocked shots, team offensive rebounds, and free
throws made. The reasoning behind this decision is that any given team can score an amount
of points that is limited by the number of field goals attempted for any particular game.
Furthermore, field goal attempts are limited by the number of possessions a team has per
game, which are increased with offensive rebounds and decreased with turnovers.
