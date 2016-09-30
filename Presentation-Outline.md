Intro (Adam):

introduced
Have you ever wondered if anyone you share the train with were secretly robots? If you’re familiar with the game Mafia, Bot or Not is the perfect game for you to sharpen your Robot hunting skills. 
Here at DBC, a lot of us enjoy playing board games and we wanted to create something that simplified but still enhanced the player experience. 



The premise of the game is that someone will be randomly selected to pick a team for a mission. They have to choose wisely for if there is a robot is on a mission, they could make he mission fail. 

**Hand over to Melissa**

-This is our main page where you could create a game and game code or you could join a game with a code provided by someone who started a game. You can play with 5-10 players on any device. 

*Run two missions, passing one and failing one. 

Failing a mission(Matt):
Explain the flow of the game starting from the ‘create mission’ button. 
-Create Mission will take you a screen where you’ll be able to pick people to take on a mission.
-The number of people you can take on a mission will be determined by the round you’re in.
-After submission of the proposed mission, everyone will be able to approve or reject the mission.
-Once everyone has voted, you’ll be taken to a screen that will show the results.
-Those you were picked to go on a mission will be taken to a screen where they’ll be able to Succeed or Fail a mission. Others will be taken to a waiting screen. 
-Once those on the mission have voted, the results will display and show whether Humans or Robots won.

*While going through a mission that will succeed*

**Handover to Anders**

So this is a single page app that we built using Ruby on Rails as back-end with a JavaScript front-end using Facebook's React with some sprinkles of Twitter Bootstrap on the top.

With the mandatory tech stack description out of the way, let me highlight three things:

1 A game like this requires that all players have the latest information at any given time. You don't want to have to hit the refresh button every 5 seconds to get the latest information.

In order to solve this we ended up using the SetInterval from JavaScript Web APIs to ask the server for the latest information at given intervals.

2 This is a game about withheld information and hidden loyalty. It's about lying to your friends. We therefore need to give users different information. If you are The Terminator you can see who the other robots are, but you cannot see who Sarah Connor is.

To accomplish that we effectively built our own router in Javascript with React components going 9 levels down, just to play a single mission.

3 Finally, it turns out quite a few things that can go wrong when the game is played by actual human beings, and not robots like Matt and Melissa here. So a big thanks to all the play testers in the Salamander cohort.

On that note, we'd like to invite y'all over to Bot Or Not. Discover the joys of lying to friends as well.

Game Over.


