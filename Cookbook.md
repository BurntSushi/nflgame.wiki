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