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