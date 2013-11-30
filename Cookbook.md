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

# Calculate Third Down Conversion Rate for Week 1 games in 2013

This is spawned from Issue 36 - https://github.com/BurntSushi/nflgame/issues/36 for more details

```
import nflgame

year, week, season_type = 2013, 1, 'REG'

def third_down(teamname, play_gen):
    attempts = 0
    conversions = 0
    for p in play_gen.filter(team=teamname, third_down_att=1):
        attempts += 1
        conversions += p.third_down_conv
    percentage = float(conversions)/float(attempts)*100
    return '%s: %s of %s (%.2f%%)' % (
        teamname, conversions, attempts, percentage)

games = nflgame.games(year, week, kind=season_type)
for game in games:
    print third_down(game.home, game.drives.plays())
    print third_down(game.away, game.drives.plays())
```

# Calculate Number of Sacks for a Team

This is spawned from Issue 48 - https://github.com/BurntSushi/nflgame/issues/48

```
import nflgame

def get_total_sacks(s, w, t):
	games = nflgame.games_gen(s, w, t, t)
	plays = nflgame.combine_plays(games)

	sks = 0
	for p in plays.filter(team=t):
		if p.defense_sk > 0:
			sks += 1
	return sks

print get_total_sacks(2013, None, "BAL") 			#Get all sacks by Baltimore in all of 2013
print get_total_sacks(2013, 7, "BAL")    			#Get all sacks by Baltimore in week 7 of 2013
print get_total_sacks(2013, [1,2,3,4,5,6,7], "BAL") #Get all sacks by Baltimore in weeks 1 thru 7 of 2013
```

# Calculate Sack Yardage for a Team

This is spawned from Issue 48 - https://github.com/BurntSushi/nflgame/issues/48

```
import nflgame

def get_total_sack_yardage(s, w, t):
	games = nflgame.games_gen(s, w, t, t)
	plays = nflgame.combine_plays(games)

	skyds = 0
	for p in plays.filter(team=t, defense_sk__gt=0):
		skyds += p.defense_sk_yds
	return skyds

print get_total_sack_yardage(2013, None, "BAL") 			#Get all sack yardage by Baltimore in all of 2013
print get_total_sack_yardage(2013, 7, "BAL")    			#Get all sack yardage by Baltimore in week 7 of 2013
print get_total_sack_yardage(2013, [1,2,3,4,5,6,7], "BAL")  #Get all sack yardage by Baltimore in weeks 1 thru 7 of 2013
```

# Print Winners and Losers per Week

This is spawned from Issue 28 - https://github.com/BurntSushi/nflgame/issues/28

```
import nflgame
games = nflgame.games(2013, week=[1,2,3,4,5]) #Print for weeks 1-5 of the 2013 season - adjust as needed
for g in games:
	print "{0} Won Over {1} - Week {2}".format(g.winner, g.loser, g.schedule['week'])
```

# Various Filtering of Drives in a Single Game (Patriots @ Bills)

```
import nflgame

# Utility function to print out some basic info about a drive
def print_drive_info(drive):
	print "Drive {0} - Team {1} - First Downs {2} - Result {3} - Total Yds {4} - Penalty Yds {5} - Play Count {6} - Possession Time {7} ({8} seconds) - From {9} Until {10}".format(drive.drive_num, drive.team, drive.first_downs, drive.result, drive.total_yds, drive.penalty_yds, drive.play_cnt, drive.pos_time, drive.pos_time.total_seconds(), drive.field_start, drive.field_end)	

#Find our game
g = nflgame.one(2013, 1, "BUF", "NE")

print "\nFilter & Print Drives with 3 or more First Downs"
for drive in g.drives.filter(first_downs__ge=3):
	print_drive_info(drive)

print "\nFilter & Print Drives with 5 or more Plays"
for drive in g.drives.filter(play_cnt__ge=5):
	print_drive_info(drive)

print "\nFilter & Print Drives Resulting in a Punt"
for drive in g.drives.filter(result="Punt"):
	print_drive_info(drive)

print "\nFilter & Print Drives with 20 or less Yards"
for drive in g.drives.filter(total_yds__le=20):
	print_drive_info(drive)

print "\nFilter & Print Drives where the Defense has more Penalty Yards than the Offense"
for drive in g.drives.filter(penalty_yds__gt=0):
	print_drive_info(drive)

print "\nFilter & Print Drives where the Offense has more Penalty Yards than the Defense"
for drive in g.drives.filter(penalty_yds__lt=0):
	print_drive_info(drive)
```

# Basic Graphing using matplotlib

It is said that a picture is worth a thousand words. Using the open source matplotlib we can graph the stats from nflgame to give a visual representation.

Here are some example images:

```

```