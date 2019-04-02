Link to Blog - 
[Blog](https://jacobtynski.blogspot.com/2019/01/w3-survived-sprint-1.html)

Overview

Backlog

* spent 4 hours creating and testing the current environment.

* spent 2+ hours on wireframes

* spent ~5 hours of planning in meetings

* spent 1 hour researching quad trees and other physics related code(found a library)

* spent 1 hour researching and understanding the lighting in A-FRAME(searching and reading the wiki)

NEXT SPRINT

* Research procedural generation for island

* Research physics libraries

* Research VR and phone connection over a web environment


Blog

Participated in several meetings to determine our project. We created several ideas before agreeing upon one that we felt everyone was excited to work on and covered all of the bases. The WebVR/phone survival game began with quite a few more meetings to discuss the contents and overall plan to the game. These meetings covered everything from contents and interactions to the colour pallet of the game.
I started to work on programming the game in JavaScript to get a feel for sizes of 3D models and performance of WebVR.

Added models that get placed randomly in the world
Researched how to create proper ambient lighting. Discovered that light does not bounce off of
objects(no ray tracing) so any face in shadow would be the same colour and value as another face
in shadow. This means that you cannot tell where the faces end and your geometry just looks like
a silhouette. So to bring light to the shadows of the geometry I created directional lights to 
fake the look of light bouncing off the ground.

Added 4 directional lights

 	- 1 for harsh sunlight (casts shadows, high intensity)
 	- 3 for fake bounce light (doesn't cast shadows, low intensity)
 		- Bottom faces
		- Angle to hit 2 faces at the same time(side faces)
 		- Opposite angle to hit the other 2 faces at the same time(side faces)

Created a few wireframes to double as concept art on how the VR experience should play out.


15+ hours worked

SPRINT 2:
https://jacobtynski.blogspot.com/2019/01/w3-survived-sprint-2.html

SPRINT 3:
Blogs will be posted directly in here after this week until I find another area to post. The current method "Blogger" is being removed for good.
https://jacobtynski.blogspot.com/2019/02/w3-survived-sprint-3.html

SPRINT 4:
Okay, this is actually the last one
https://www.blogger.com/blogger.g?blogID=8988251250515370477#allposts/postNum=0

SPRINT 5:
Over the past week or so I have been extremely busy with school work that was pushed back to just after reading week. My computer was rendering my movie assignment from tuesday night until sunday morning. Any time that it was not rendering I was animating, researching sounds/music or sleeping. This sprints update is very small. Nevertheless, some work has been done just no results to show for it. 

* worked on player movement
* researched oculus controls
* refined type of player movement

After some more research and testing with other games movement. I discovered that our original plan to have the joystick move the player throughout the world was going to be a bad idea. The scale of motion sickness and always feeling unstable did not make for a good experience unless the player was sitting down. Games where the player was flying realistically or sitting in a car or plane, normal player movements felt fine. However, when it came to walking using the joystick the disconnect between what the brain was seeing and what the body was doing wasn't ideal. Probably worse than when you just get off the treadmill. So to be more friendly to new users of VR and people that do get motion sickness as it is, we have decided to switch to teleportation controls. Changing the controls does not really set us back at this point in time as the player code is not finished, it will also not need to be changed too much to switch control types.

Around 4 hours was spent on this sprint

SPRINT 6:
This week was one of those weeks where a lot of effort was put in and nothing to show for it. I had tested and tried out several control types and didn't get any of them working. I am missing some bit of information or have some kind of misunderstanding with how the libraries work and will be resolving the issues with the TA and prof. during the next scrum meeting. Most of the code that I found was supposed to work with a copy paste, and they did not. Once the controller issue is fixed, I will be able to add the user interaction. During my down time from the controller issues I re-visited the terrain generation code and adjusted a few areas to allow for smoother terrain. I also identified several problems with the terrain code and have a plan to fix them for the final product.

About 6 hours was spent on this sprint.

SPRINT 7:
https://jacobtynski.blogspot.com/2019/03/w3-survived-sprint-7.html

SPRINT 8:
https://jacobtynski.blogspot.com/2019/03/w3-survived-sprint-8.html

SPRINT 9:
This sprint everything finally came together. With the help of another group and the continuous help of the professor and TA, the axe mechanic works exactly as intended. Along with it, a chopping sound was added as well as haptic feedback for the controllers for when the axe collides with the tree.

I also did a quick test with a family member to see what they could do with minimal information. It was clear from the test that more visual feedback is needed including current tasks and dropping items for the user to pick up after a tree is chopped down.

Lastly I started to chip away at the code for the players inventory so that the bag information can be sent to the mobile users/server.

Now that I have a framework that is running properly I expect to have the rest of the tools done within the next sprint, or at least very close.

About 12 hours was spent on this sprint.

SPRINT 10:
A few crucial tasks were completed during this sprint. I spent a few hours testing and merging everyone's code into the master branch. After this was done I started to connect the mobile portion with the VR portion by adding events to send information to and from the server. The player on mobile can now create the tool and send it to the server for it to relay to the player in VR. I added code to allow functionality for any number of tools that we wish to implement, such as our fire bow and hammer. From there I added logs that spawn at the base of the trees, adjusted and fixed sound problems and set up code for the next tool, the fire bow. The fire bow has pseudo code in which is based off the axe code, so the final implementation of this tool is really close to complete with the exception of bug testing. In addition to the completion of the tools, I also started to adjust how trees and other objects spawn into the world. I have prevented certain objects from spawning on top of each other and shortened their code to one for loop so that it's easier to read, understand and manipulate if we so choose to later (anyone code go in and change a few values or add an if condition for another type of tree if needed so it does not have to be me). After several meetings we have decided that we were on track to completing our MVP, and have divided the remaining work up to spread the last load before we need to refine and test our final product.

About 11 hours was spent on this sprint.