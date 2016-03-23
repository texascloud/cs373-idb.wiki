# REST API
## Purpose
The purpose of the RESTful API for the Games Observatory is to provide users a way to access website content through a series of GET requests. Currently, there are three pillars of content for the website: games, companies, and timeline, and each pillar has two endpoints: all or specific.  

## Games
### All Games Endpoint
+ **URL:** http://findgamesfor.me/games
+ **Parameters:** None 
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list of all the games on the website in JSON file format.

### Specific Game Endpoint
+ **URL:** http://findgamesfor.me/games/{id}
+ **Parameters:** id of the game 
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a specific game from the website in JSON file format.
