# Welcome to NBAStatsDB.
NBAStatsDB will create and manage a database of a lot of stats from the NBA.  
the data is taken mainly from stats.nba and BREF(basketbball-reference.com).  
using the app you can create your own version of stathead or the league stats site, but without limits.  
you get the full raw data to play with.


**the app can be splited into two main parts:**

## Resources:
a resource represent a type of data which is collected, mainly, from one source.  
for example the Boxscores Starters resource represent the starters data that can be retrieved through the [lineups page](https://www.basketball-reference.com/teams/BOS/2023/lineups/) of every team in every season.

### Messages
the resource includes messages that tells the user what is the state of the data that the resource is responsible for(for example, if there is a game that is missing any starters data).

### Actions
the resource also includes the actions that you can use to get the data that the resource is responsible for. 
each action has its own parameters. 

#### dependencies
notice that some actions relay on other data in the database to exist to do their job.  
for example the PBP actions use the teams boxscores in the database to get every relevant game that misses PBP data.  
if a game does not exist in the database the app wont know even that the game exist and wont download the PBP data for him.


## Pre-set actions groups:
this feature allows you to configure by yourself a sequence of action to run automatically one after another.  
this feature can save you a lot of time if you want to update a lot of things by one action.  
the app comes with 2 pre-configured groups.  
#### basic update 
updates basic data such as players indexes, boxscores and playoff series.  
#### update boxscores 
updates only the boxscores and the players index.


## Using the data:
to use the data all you need is a database explorer and to know sqlite.  
while using the app i wrote a lot of [views](https://github.com/AssafCohen3/NBAStatsDB/blob/master/Database/views.txt) and [queries](https://github.com/AssafCohen3/NBAStatsDB/tree/master/Database/Queries) that you can use.  
