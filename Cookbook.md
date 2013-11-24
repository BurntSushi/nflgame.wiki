# Create a CSV file with all games in the 2013 Regular season

```
import nflgame
import nflgame.schedule
import csv

schedule_games = nflgame.schedule.games

with open('2013 Schedule.csv', 'wb') as csvfile:
    schedulewriter = csv.writer(csvfile, delimiter=',')
    schedulewriter.writerow(['Home', 'Away', 'Week', 'Year'])
    for (y, t, w, h, a), info in schedule_games:
        if y == 2013 and t=='REG':
            schedulewriter.writerow([h, a, w, y])       
```

# Create a CSV file with all player names and demographics

Credit to @ochawkeye

```
import nflgame
import csv

players = nflgame.players

with open('All Players2.csv', 'wb') as csvfile:
    playerwriter = csv.writer(csvfile, delimiter=',')
    playerwriter.writerow(['NFLID', 'Height', 'Weight', 'DOB', 'College'])
    for p in players:
        if '-' in players[p].height:
            height = '%s\'%s"' % (players[p].height[0], players[p].height[2:])
        else:
            height = players[p].height
        playerwriter.writerow([
            p,
            height,
            players[p].weight,
            players[p].birthdate,
            players[p].college])
```

# List all QBs that played against Buffalo

This specific example lists all QBs that played against Buffalo in 2013.  You can update the team variable to meet your specific needs
```
import nflgame

opponent_team = 'BUF'

games = nflgame.games_gen(2013, home=opponent_team, away=opponent_team)
players = nflgame.combine_max_stats(games)

for p in players.filter(team__ne=opponent_team, passing_att__ge=1):
    print '%s, %d completions for %d yards and %d touchdowns.' \
          % (p.name, p.passing_cmp, p.passing_yds, p.passing_tds)
```

# List the top 50 targeted Receivers during 2013 in weeks 1 thru 6

```
import nflgame
games = nflgame.games(2013, week=[1, 2, 3, 4, 5, 6])
players = nflgame.combine(games, plays=True)

for p in players.sort('receiving_tar').limit(50):
    print p, p.receiving_tar
```