Allow me to explain the "Wall of Fame"...

This is a totally unique feature of the Practical Lightning Arcade...

As with most arcade systems Hall of Fame scores are recorded as the highest points ever scored for each individual game. These scores should survive an arcade reset and represent a target to strive for to be come the ultimate champion of that game...

Once an arcade has been reset (all scores zeroed out) a new contest for arcade champion effectively begins.

Practical Lightning is designed so that the arcade reset should be an annual occurrence (unlike many sites that seem to reset all the time for no apparent reason.) The wall of fame feature preserves for posterity the seasons' top three finishers and provides a way for them to "go into the record books" for their achievement (rather than just being wiped-out at arcade reset.)

The battle for HOF is never ending but the battle for arcade champion is a year-long event.

The way it works is that you determine the date on which you will reset the arcade (for DeBurger Game Room that is 00:01 on April 1st each year.)...

Set the countdown timer to display how long until reset and let it run...

When the time is up and the time for reset has come you should then take the snap-shot. You only get one snap-shot per calendar year. If you need to remove a snap-shot (say a test shot) you will need to run the following query:

`DELETE FROM `phpqa_wall` WHERE `phpqa_wall`.`Wyear` = '2019'`

...or whatever year it happens to be.

 

Once you take the Snap-shot, verify the information has been preserved on the "Wall of Fame" page then go to games manager and select to "show all" check the box to "select all" scroll to the bottom of the page and select to perform "Clear Scores"  and click "Go" this will wipe-out all current scores but leave all HOF scores intact.

 

That's what that is :D