Welcome to the TitaniumPolitics wiki!

# Project goal of this quarter (~August 2025)

Finish a vertical slice of the game.

## Characters

We will have six different characters with corresponding portraits: The player character, The Controller, The Observer, The old mechanic, The infrastructure division leader, ?

We have a lot more characters in game currently. They can reuse existing assets or use AI generated assets for now.

Read [Characters Page](https://github.com/truewis/TitaniumPolitics/wiki/Characters) for more information.

## Locations

We will have functional mines, reservoirs, farms, hangers, the generator, the main control room, and the observatory.
Places without proper art can use generated assets for now.

Read [Locations Page](https://github.com/truewis/TitaniumPolitics/wiki/Locations) for more information.

## Gameplay

The player character joins the infrastructure division as a newbie. They will be introduced to the world for the first two (subject to change) days. Suddenly the division leader falls ill. The player character remains ambivalent, but a series of events turn them to be the next leader. To be the leader, they have to first be nominated as a candidate, and then win the election by a popular vote. A good strategy is to promote themselves, and befriend the higher-ups.  

The game begins with the player character joining the infrastructure division. They will work and receive salaries until the infrastructure division leader falls ill. The infrastructure division leader will resign, leaving the position empty. 

After the election, the player will learn how to manage the division. This is not a scope of the current quarter.

Read [Politics Overview](https://github.com/truewis/TitaniumPolitics/wiki/Politics-overview/) for more information.

## AI

We need AI agents to compete with the player character to win positions. Currently they handle daily routines like attending meetings and fulfilling personal needs (food, etc).

## UI

We have Locations UI, Apparatus UI for each place, Information UI, and home UI for sleeping, eating, and managing personal resources.
UIs must be further polished.

## Writing

Writing is presented in two forms, as events and as text bubbles.


Each event consists of a dialogue, which is presented in a typical format where portraits are displayed and the player can view the next line by tapping space bar or the screen. For the sake of simplicity, the outcome of each dialogue is fixed and no dialogue options exist. However, events are only played when their conditions are met; you can control the flow of the plot by specifying event conditions.


Text bubbles are shown above character portraits in meetings. Compared to events, the lines are shorter, and intended to be used for repeated lines. You can also specify the condition, e.g. so that it only appears when a specific character is in the meeting.

## Sound and Music

Currently each place has a corresponding sound clip (~1s long). Two background soundtracks exist in game, composed by Jinseo Park.

## Core Values

This game aims to deliver the experience of real-world human management. This is characterized by the stochastic unfolding of events, unpredictable yet somewhat reasonable non-playable characters, and complex interactions between characters.

The main challenge in achieving this goal is making the game interesting. In the real world, politics isn't necessarily fun.

So, what is fun? According to the Theory of Fun, a player gradually masters a skill set and receives feedback as they progress. In this game, the skill set involves not only allocating resources such as time and labor (as in other management games) but also inferring the hidden intentions and relationships between characters based on the available evidence.

How is feedback implemented? Traditionally, the reward for mastering a skill set is that the player character "grows"—gaining abilities that allow them to explore a broader part of the world. In this game, that growth is represented by climbing the hierarchy. However, this approach greatly reduces replayability, since once a player has experienced everything the world has to offer, they may not feel compelled to start over.

Another reward is waiting for management nerds: new graphs and visually appealing control panels as you climb up the ladder of politics. You will be able to plot the manufacturing production, economy, population, estimation of political opinions, control the military and appoint middle managers using dedicated interfaces.

If rewards come in the form of unlocked abilities and graphics, what then is the penalty for a poor skill set? This is one of the eternal challenges in game design. In a classic rogue-like, failure means starting over. For some players, this creates a compelling and challenging environment; for others, it’s simply frustrating and tedious—even if the monotony is mitigated by a procedurally generated world with each new playthrough.

For this reason, many management games include a free save/load system, allowing players to undo their actions. This game will adopt a similar feature—but with a twist: creating a save will cost in-game time, to prevent infinite dice-rerolling.
