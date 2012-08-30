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
