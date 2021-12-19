# Feature building

All of the features were made for the home team, the away team, as well as the difference between them. I tried to implement rolling for some of the features but I was having trouble getting them working. The two features I was able to get them working for was the batting average and the WHIP.  
***

### Pitching Features
As suggested by the professor the pitcher has a large influence on the outcome of a game so I first looked at making features about them. Below are the features that I was able to make or use.

* innings_pitched
* pitches / days since last pitched
* walks plus hits / innings pitched
* season ERA / Career ERA
* career strikeouts / walks
* season strikeouts / walks
* strike outs - walks 

### Hitting Features

I did not spend as much time as I wanted to on these features. I can think of a lot of different ones but not sure how to do it in SQL. The only useful feature that came out of this process was the different implementations of batting average.  

## Feature Analysis 
The main things I did to tell if the features that I made where of any use at all are the weighted difference of mean, correlation matrix, and brute force metrics. The first thing I noticed was on the correlation matrix the home, away and diff types of each feature are highly correlated. I did not expect the home and away teams to be so highly correlated.  Based on the weighted difference of mean metrics and plots the difference between the teams are the best predictors.  These plots can be found in the docker_hw file after running the container.  Some of the features that failed were the ones made with Pitching stats table.  These did not perform well with the weighted difference of mean and brute force metrics so I did not include them in the final model. I ended up only using the ten best features which are listed below.

* away_whip
* dif_innings_pitched
* home_whip
* dif_annual_ba
* home_innings_pitched
* home_annual_ba
* away_innings_pitched
* away_carrer_so_b
* away_pitchesThrown


