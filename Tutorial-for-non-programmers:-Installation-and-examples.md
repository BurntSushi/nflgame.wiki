# What is nflgame?

nflgame is a convenient tool that can be used to programmatically analyze 
statistics from NFL games. The data is retrieved directly from NFL.com. In 
fact, it's the same data used to power NFL.com's live updating Game Center. 
(For the curious, the data is not scraped&mdash;it is taken directly from a 
JSON feed.)

Even if you aren't a programmer, I believe nflgame should still be simple and 
intuitive enough to at least play around with. At the very least, you can 
export all of the data to Excel where you might be more comfortable.

# Who should be reading this?

This tutorial is particularly targeted at people with little or no programming 
experience. Those with programming experience should feel encouraged to skip 
ahead and skim the examples for how to use nflgame's API. (However, you may 
find [nflgame's API documentation](http://burntsushi.net/doc/nflgame/) to be 
more appropriately condensed.)

# How do I install it?

nflgame is written in Python, which is a popular programming language. Python 
can run on many platforms, including Windows, Linux and Mac. In order for you 
to be able to use nflgame, you'll first have to install Python. Python can be 
downloaded at [python.org](http://python.org/download/). If you're using 
Windows, you'll want to download either the "Python 2.7.3 Windows Installer" or 
"Python 2.7.3 Windows X86-64 Installer" file. If you know you have a 64 bit 
system, choose the second. Otherwise, there is no harm in using the first.

(**Note:** It is possible that Python is already installed on your system for 
other programs. If it is, please make sure it is at least version 2.7 and 
**not** 3.x.x. If it isn't, just proceed with these instructions as 
normal&mdash;installing a different version shouldn't interfere with existing 
installations.)

(**Note for Mac/Linux users:** You very likely already have Python on your 
system. Please make sure that Python 2.7.x is installed, and if it isn't, use 
your distribution's package manager to install it. Once that's done, you should 
be able to install nflgame by simply running `sudo pip-2.7 install nflgame`. 
You can now skip ahead to the next section.)

After it has downloaded, run the installer and hit next through the install 
screens. After that's done, there should be a new entry in your start menu 
called something like "Python2.7". Remember that, because we're going to use a 
program in that Python2.7 folder in a bit. Python is now installed on your 
system.

Now all you have to do is install nflgame. Download the "MS Windows installer" 
file from [nflgame's PyPI page](http://pypi.python.org/pypi/nflgame/). (If it 
has "linux" in the name, that's OK&mdash;it just means that I made the 
installer on Linux.)

After that's downloaded, run the installer just like you did for Python. Click 
next through the screens. If there are some errors about keys not being found, 
that's OK&mdash;just hit OK and click next until it's done.

Once that's complete, everything should be installed and ready to go. Open your 
start menu, find the Python2.7 folder, click it, and then click on the "IDLE" 
program.

# Using IDLE and nflgame to get NFL statistics

(**Note for Mac/Linux users:** Instead of using IDLE, simply open a terminal 
and type `python2.7`, or if that doesn't work, `python2`&mdash;and then hit 
enter.)

If you're following along, you should have the IDLE program open. IDLE is an 
*interpreter* which allows you to run Python code on the fly. You can do a 
little experimenting and try some basic math:

(The lines starting with ">>>" are prompts where *you* type. After you type a 
command, press enter. The lines that don't start with a ">>>" are output from 
the previous command.)

```python
>>> 5 * 5
25
>>> 1 + 2 + 3 + 4 + 5
15
>>> 10 / 5
2
>>> 1 - 10
-9
```

However, I suspect you're reading this so you can learn how to use nflgame. (If 
you do want to learn more about Python, you can either go with a [gentle 
introduction](https://hkn.eecs.berkeley.edu/~dyoo/python/idle_intro/index.html) 
or if you're more ambitious, you can [learn it the hard 
way](http://learnpythonthehardway.org/book/).) To get started using nflgame, 
you have to tell Python that you want to use it:

```python
>>> import nflgame
```

If no errors are reported, then nflgame has been successfully imported and is 
ready to be used. (If there is an error&mdash;usually called an 
**ImportError**&mdash;then it means nflgame has not been installed or had a 
problem while trying to install. Whatever the case, [please ask for 
help](https://github.com/BurntSushi/nflgame/issues) and provide ***as many 
details as you can***.) To get our feet wet, let's check out who played in last 
year's week 17 game when the Patriots smacked the Bills:

```python
>>> game = nflgame.one(2011, 17, "NE", "BUF")
>>> print game.players
[B.Hoyer, T.Brady, B.Green-Ellis, A.Hernandez, J.Edelman, S.Ridley, D.Woodhead, R.Gronkowski, W.Welker, S.Gostkowski, Z.Mesko, M.Slater, K.Arrington, M.Anderson, J.Mayo, A.Molden, N.Jones, P.
Chung, B.Deaderick, D.Fletcher, D.McCourty, V.Wilfork, N.Koutouvides, R.Ninkovich, K.Love, L.Polite, B.Spikes, S.Moore, R.Fitzpatrick, C.Spiller, G.Wilson, T.Choice, R.Martin, N.Roosevelt, D.
Nelson, S.Chandler, D.Hagan, K.Brock, St.Johnson, C.Brown, B.Coutu, B.Moorman, J.Rogers, L.McKelvin, D.Florence, J.Byrd, N.Barnett, L.Dotson, Sp.Johnson, M.Dareus, K.Heard, C.Kelsay, A.Carrin
gton, K.Morrison, A.Davis, K.Moore, B.Scott, K.Sheppard, A.Moats, A.Williams, D.Edwards]
```

We first had to tell nflgame which game we want to inspect. We do that by 
calling a function called `one` which always returns a single game. A game can 
be specified by the year, week number and the home and away teams (where the 
home team always comes first). The game returned by `one` is now stored in the 
`game` variable. (In Python, the `=` sign means "assign the thing on the right 
to the thing on the left.")

Using the game stored in the `game` variable, we can access every player in the 
game using the `players` property, which is accessed by `game.players`. We then 
print it using the `print` statement&mdash;which simply echos a list of player 
names in the game.

Let's get a little more interesting. What if we wanted to see who threw passes 
in the game? We can search our list of players using methods that filer the 
data. Assuming the `game` variable still holds that week 17 NE vs. BUF game:

```python
>>> print game.players.passing()
[B.Hoyer, T.Brady, R.Fitzpatrick]
```

We can do the same thing for rushing, receiving, defense or kicking:

```python
>>> print game.players.rushing()
[B.Hoyer, B.Green-Ellis, A.Hernandez, J.Edelman, S.Ridley, D.Woodhead, R.Fitzpatrick, C.Spiller, G.Wilson, T.Choice]
>>> print game.players.receiving()
[B.Green-Ellis, A.Hernandez, D.Woodhead, R.Gronkowski, W.Welker, C.Spiller, T.Choice, R.Martin, N.Roosevelt, D.Nelson, S.Chandler, D.Hagan, K.Brock, St.Johnson]
>>> print game.players.defense()
[S.Gostkowski, B.Coutu]
>>> print game.players.kicking()
[S.Gostkowski, B.Coutu]
```

To close out this first section, let's see how we can look at more than a 
player's name. In order to do this, we need something called a loop&mdash;which 
is simply a way to walk through each player in the lists we printed above, and 
do *something* with each player. For example, we could print each passer's 
attempts, completions and yards:

```python
>>> for p in game.players.passing():
...     print p, p.passing_cmp, p.passing_att, p.passing_yds
...     
... 
B.Hoyer 1 1 22
T.Brady 23 35 338
R.Fitzpatrick 29 46 307
```

Here we use Python's for loop to walk through each player that has a passing 
statistic. We store each player in the variable `p`. Finally, since we 
restricted our list of players to players that have passed the ball, we can 
access passing statistics such as `passing_cmp`, `passing_att` and 
`passing_yds`&mdash;which are properties of the player stored in `p`.

## Filtering player lists

In the previous section, we saw how to get lists of players with certain 
statistics like passing, rushing or receiving. But what if we want to filter 
those players even more? Perhaps we're only interested in players on the 
defense that have two interceptions:

```python
>>> print game.players.defense().filter(defense_int=2)
[S.Moore]
```

The `filter` method here filters only the players with defensive stats since 
we've used `game.players.defense()`. The filter says, "Take only players in the 
list whose property `defense_int` is equivalent to 2." We can also use filter 
to look at only the home team players:

```python
>>> print game.players.filter(home=True)
[B.Hoyer, T.Brady, B.Green-Ellis, A.Hernandez, J.Edelman, S.Ridley, D.Woodhead, R.Gronkowski, W.Welker, S.Gostkowski, Z.Mesko, M.Slater, K.Arrington, M.Anderson, J.Mayo, A.Molden, N.Jones, P.
Chung, B.Deaderick, D.Fletcher, D.McCourty, V.Wilfork, N.Koutouvides, R.Ninkovich, K.Love, L.Polite, B.Spikes, S.Moore]
```

In this case, New England is the home team, so only players on the Patriots are 
returned.

A more advanced use of `filter` is to use *functions* to determine whether a 
particular stat should be filtered or not. For example, here we look at every 
player in the game with *at least* one interception:

```python
>>> print game.players.defense().filter(defense_int=lambda x: x >= 1)
[A.Molden, D.McCourty, S.Moore, N.Barnett]
```

And finally, filter attributes can be combined:

```python
>>> print game.players.defense().filter(home=True, defense_int=lambda x: x >= 1)
[A.Molden, D.McCourty, S.Moore]
```

Which returns only players on the home team that have at least one interception.

## Sorting results

One of the most important aspects of viewing statistics is the ability to sort 
them. Sorting works much like everything else we've seen so far. It is a method 
that can be used on any list of players.

For example, we might want to see a list of rushing leaders in the game by 
yards:

```python
>>> for p in game.players.rushing().sort("rushing_yds"):
>>> ...     print p, p.rushing_att, p.rushing_yds
>>> ...     
>>> ... 
S.Ridley 15 81
C.Spiller 13 60
R.Fitzpatrick 5 36
A.Hernandez 2 26
B.Green-Ellis 7 22
J.Edelman 1 6
G.Wilson 1 6
D.Woodhead 1 5
T.Choice 1 4
B.Hoyer 3 -2
```

Or we could sort rushers by attempts:

```python
>>> for p in game.players.rushing().sort("rushing_att"):
>>> ...     print p, p.rushing_att, p.rushing_yds
>>> ...     
>>> ... 
S.Ridley 15 81
C.Spiller 13 60
B.Green-Ellis 7 22
R.Fitzpatrick 5 36
B.Hoyer 3 -2
A.Hernandez 2 26
J.Edelman 1 6
D.Woodhead 1 5
G.Wilson 1 6
T.Choice 1 4
```

## Getting a particular player's statistics

Perhaps you only care about the statistics of a few star players. nflgame 
provides a way to look up statistics by player name:

```python
>>> tom_brady = game.players.name("T.Brady")
>>> print tom_brady, "\n", tom_brady.formatted_stats()
T.Brady 
passing_twoptm: 0, passing_twopta: 0, passing_att: 35, passing_ints: 1, passing_tds: 3, passing_yds: 338, passing_cmp: 23, fumbles_lost: 0, fumbles_trcv: 1, fumbles_rcv: 1, fumbles_tot: 1, fu
mbles_yds: 0
```

Here we use the `name` method which works on any list of players. It searches 
the current list of players with a player that has a name matching the one 
provided. (**Note:** Names are always first initial, followed by a ".", 
followed by the last name with *no* spaces. The names are this way because it 
is how the NFL formats their GameCenter data.) If no player is found, a special 
value called `None` is returned.

In this example, we load a player into the aptly named `tom_brady` variable. We 
then print the player's name and a roughly formatted list of all statistics 
available for the player in this particular game. The formatted statistics are 
accessed with the `formatted_stats` method, which works on every player. (There 
is also an `all_stats` method that returns a dictionary of statistics.)

## Who scored?

Another convenience method that works on any list of players is the 
`touchdowns` method. It filters out the players to only those who have hit 
pay-dirt. For example, we can look at every player who scored in this game:

```python
>>> for p in game.players.touchdowns():
>>> ...     print p, p.tds()
>>> ...     
>>> ... 
T.Brady 3
B.Green-Ellis 2
A.Hernandez 1
R.Gronkowski 2
R.Fitzpatrick 2
C.Spiller 1
T.Choice 1
St.Johnson 1
```

For each player, we print out the player's name and the total number of 
touchdowns credited to the player across all statistical categories.

## Game information

There is a host of information related to the game itself that may also be 
interesting to see. Such things include the current game time, the score, the 
quarter, scoring plays, etc. Here are a couple examples:

```python
>>> print g.winner
NE
>>> print g.game_over()
True
>>> print g.score_home, g.score_away
49 21
```

And of course, checking out all of the scoring in this game is particularly
startling:

```python
>>> for score_play in g.scores:
...     print score_play
...     
... 
BUF - Q1 - TD - T.Choice 4 yd. run (B.Coutu kick is good) Drive: 8 plays, 80 yards in 3:42
BUF - Q1 - TD - St.Johnson 18 yd. pass from R.Fitzpatrick (B.Coutu kick is good) Drive: 10 play
s, 70 yards in 4:33
BUF - Q1 - TD - C.Spiller 15 yd. pass from R.Fitzpatrick (B.Coutu kick is good) Drive: 6 plays,
 82 yards in 3:07
NE - Q2 - TD - B.Green-Ellis 1 yd. run (S.Gostkowski kick is good) Drive: 9 plays, 77 yards in
3:50
NE - Q2 - TD - A.Hernandez 39 yd. pass from T.Brady (S.Gostkowski kick is good) Drive: 7 plays,
 81 yards in 3:17
NE - Q3 - FG - S.Gostkowski 47 yd. Field Goal Drive: 9 plays, 50 yards in 2:41
NE - Q3 - FG - S.Gostkowski 20 yd. Field Goal Drive: 9 plays, 71 yards in 3:25
NE - Q3 - TD - R.Gronkowski 17 yd. pass from T.Brady (D.Woodhead run) Drive: 5 plays, 25 yards
in 2:22
NE - Q4 - TD - B.Green-Ellis 3 yd. run (S.Gostkowski kick is good) Drive: 2 plays, 47 yards in
0:48
NE - Q4 - TD - R.Gronkowski 7 yd. pass from T.Brady (S.Gostkowski kick is good) Drive: 14 plays
, 88 yards in 7:21
NE - Q4 - TD - S.Moore 21 yd. interception return (S.Gostkowski kick is good)
```
