# Specifications we menaged to achieve

***
## Game specific requirements:
   We implemented the complete set of rules, including the advanced rules. Then we tried out our personal idea of a fifth 
   player and implemented it. So generally we should have covered all the game specific requirements.

## Game agnostic requirements:
   We used the MVC pattern to make a neater distributed system structure with one **server** handling many **clients**, 
   implementing both socket and rmi and being able to manage these two different technologies at the same time exploiting 
   Java functionalities. We then implemented the CLI and GUI in order to interact with the user, and this again is 
   completely transparent to the user who can freely choose one from the other before starting to play. About the optional 
   game-agnostic requirements we implemented the login based section, but unfortunately we didn't have the opportunity to 
   finish the part regarding the statistics so we didn't add this functionality.

