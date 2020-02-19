# Design journal for my prototype - 18/02/2020

### Pre-Playtesting

## Concept and execution behind prototype 3

For this week, I wanted to make a game using the terrain mechanic inside Unity. I also wanted to incorporate AI enemy to create more tension and stress for the player. 

I ended up with a game called "Find the cactus first", because I found that the cactus model was green and could be somewhat camouflaged inside the green terrain (among the trees). 

## Design Question
This week, I wanted to see if players can feel a sense of urgency inside a huge wide terrain (despite the feeling of an open space). 

## Questions for the player

* How do you feel when playing the game?

* Do you want to explore around or rather are you focused on only looking for a cactus inside a green environment?

* Is there any changes to the environment you'd like to make? Any mechanics you'd want to add/remove?

* Should I have multiple AI enemies? or just one?

* Should the player know where its enemies are located?

* Should the player be able to attack its opponent(s)?

## Notes from the playtesting
This week I directly asked questions from the github above. 

* The first thing people noticed and were exposed to was my green and floral environment. They felt a strong connection to the goal of the game, which was to find a cactus among the trees. Most people were focused on finding the cactus rather than looking at the environment. However, there was a feedback that they are both related and that having a nicer and more complex environment might affect the ambiance of looking for a cactus. 

* Suggestion was brought up that the cactus could hide or run away potentially to make the game more entertaining.

* Many suggested more and different kind of elements inside the terrain, such as having rocks, water and desert. Furthermore, there was a suggestion to have more interaction with these elements potentially depending on how to adjust the game play. 

* There was a feedback to have moving in-game elements such as random animals walking around.

* Players understood after a few re-spawns that if they climb too fast, the terrain's render would give in and they would fall through. 

* For the majority, it was hard to feel the stress of the AI competing against them because there wasn't any feedback (visually or auditory) that the AI was progressing. My concern with implementing a visual cue (such as dots on a mini map) was that the AI would lead the way to the cactus directly(as in the player just follows the AI and find the cactus that way, rather than looking by themselves). A fix to this issue would be to code an AI that wavers around or rather implement some other type of warnings to warn the player that the AI enemy is approaching the cactus. On the contrary, one player did feel chaotic and anxious exactly because they couldn't know what the AI was doing. 

* If adjustments were to be made to the AI's feedback, then the suggestion of having multiple AI enemies was approved. There is also a potential to make the game online multiplayer (for future implementations). 

* Controls were a mixed feedback. Some people liked the fact that the main character's speed and the fact that it could float up when it collided with a tree. However, some other found it to be too fast, but overall it created an interesting way of moving on the terrain. There was also a suggestion to separate the moving into a walking and dashing control. 

* The playtesters were all for being able to attack the AI, which would also need to be considered as this will affect the game play. 

## Reflection on the result of the playtest

* Make future iteration where cactus could hide or run away. 

* Make a version with the controls where the walk and dash are two different controls. 

* Include more in-game environments such as rocks, grass and water (river, pond) to make a nicer and more complex environment. 

* Consider making some adjustments to the AI's path finding in order to implement some feedback that the AI is closer to the cactus than us or consider making some feedback for the player that does not reveal the location of the cactus. 

* Adjust the overall ambiance of the game play between a nice and ambient environment and a stressful and urgent goal of finding the cactus. 