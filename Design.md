# REST API
## Purpose
The purpose of the RESTful API for the Games Observatory is to provide users a way to access website content through a series of GET requests. Currently, there are three pillars of content for the website: games, companies, and timeline, and each pillar has two endpoints: all or specific.

## Games
### All Games Endpoint
+ **URL:** findgamesfor.me/games
+ **Parameters:** None 
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list of year information from the website in JSON file format.

*Sample Response:*

```
[  
    {  
        "title":"Fallout 3",
        "genre":[  
            "Shooter",
            "Role-Playing (RPG)"
        ],
        "developers":[  
            "Bethesda Game Studios"
        ],
        "publishers":[  
            "Zenimax Media",
            "Bethesda Softworks"
        ],
        "platforms":[  
            "Microsoft Windows",
            "Playstation 3",
            "Xbox 360"
        ],
        "year":2008,
        "rating":87,
        "id":1
    },

    {  
        "title":"The Last of Us",
        "genre":[  
            "Adventure"
        ],
        "developers":[  
            "Naughty Dog"
        ],
        "publishers":[  
            "Sony Computer Entertainment"
        ],
        "platforms":[  
            "Playstation 3"
        ],
        "year":2013,
        "rating":93,
        "id":2
    }
]
```

### Specific Game Endpoint
+ **URL:** findgamesfor.me/games/{id}
+ **Parameters:** id of the game
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a specific game from the website in JSON file format.

*Sample Response:*

*Note: Assuming id = 2*
```
[  
    {  
        "title":"Fallout 3",
        "genre":[  
            "Shooter",
            "Role-Playing (RPG)"
        ],
        "developers":[  
            "Bethesda Game Studios"
        ],
        "publishers":[  
            "Zenimax Media",
            "Bethesda Softworks"
        ],
        "platforms":[  
            "Microsoft Windows",
            "Playstation 3",
            "Xbox 360"
        ],
        "year":2008,
        "rating":87,
        "id":2
    }
]
```
## Companies
Companies include both the developers who make games and the publishers who distribute them. Indie studios will not have a publisher.

### All Companies Endpoint
+ **URL:** findgamesfor.me/companies
+ **Parameters:** None
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list of all companies from the website in JSON file format.

*Sample Response:*

```
[  
    {  
        "name":"Blizzard Entertainment",
        "type":"Both",
        "founded":1994,
        "avg_rating":86,
        "num_developed":27,
        "num_published":25,
        "id":1
    },

    {  
        "name":"Bethesda Softworks",
        "type":"Both",
        "founded":1986,
        "avg_rating":79,
        "num_developed":10,
        "num_published":66,
        "id":2
    }
]
```

### Specific Company Endpoint
+ **URL:** findgamesfor.me/companies/{id}
+ **Parameters:** id of the company
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a specific company from the website in JSON file format.

*Sample Response:*

*Note: Assuming id = 2*
```
[  
    {  
        "name":"Blizzard Entertainment",
        "type":"Both",
        "founded":1994,
        "avg_rating":86,
        "num_developed":27,
        "num_published":25,
        "id":2
    }
]
```
## Timeline
The timeline is a representation of games over a period of years.

### Specific Timeline
+ **URL:** findgamesfor.me/timeline/{startYear}-{endYear}
+ **Parameters:** startYear (inclusive), endYear (inclusive)
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list the games between a specific period of time in JSON file format.

*Sample Response:*

*Note: Assuming startYear = 2013 and endYear = 2014*

```
[
    {
        "year": 2013,
        "num_games": 2000,
        "most_popular_genre": "FPS",
        "avg_rating": 8.6,
        "num_companies_founded": 5000
    },
            
    {
        "year": 2014,
        "num_games": 1900,
        "most_popular_genre": "RPG",
        "avg_rating": 9.0,
        "num_companies_founded": 3000
    }
]
```

# Models and Tables

![yUML](http://yuml.me/1546be4c.png)

UML model diagram

## Company Model

This model will contain both the developers and publishers of games with information such as the year the company is founded, how many games they have released and published, and their average rating. In the future, there will be information stored distinguishing developers and publishers in the databases.

### Parameters

+ ID - ID of the company. This variable self-increments.
+ Name - The name of the company.
+ Num_developed - The number of games this company has developed.
+ Image_url - The company logo from the IGDB API.
+ Num_published - The number of games this company has published.
+ Avg_rating - The average rating of all the games this company is associated with.
+ Year_founded - The year this company was founded.
+ Games - The games associated with this company. This data is retrieved using the association table.

## Year Model

The Year model holds all the information regarding statistics for each year. 

### Parameters

+ Year_id - ID of the year object. Because a year number is unique, the year_id is equivalent to the year. For example, the year 1998 would have a year_id of 1998 as well.
+ Num_games - The number of games released for the given year.
+ Most_popular_genre - The most popular genre for the given year. For example, if 100 out of 150 games in the year 2000 were "RPG", then the most popular genre would be the "RPG" genre.
+ Avg_rating - The average rating of all games for the given year.
+ Num_companies_founded - The number of companies that were founded this specific year.

*Note: Website uses who_made_games for now to show companies involved in games*

## Game Model

The Game model contains information regarding all games. Currently, IGDB's API will be used to populate this table as well as the Company table.

### Parameters

+ Game_ID - ID of the game object. The ID will self-increment as we add more values into the Game table.
+ Name - Name of the game. The IGDB API also pulls information like alternate names for the game, which may be integrated in a future project release.
+ Image_URL - The image for the game.
+ Rating - The rating the game received. This rating is pulled from IGDB, just like the other information regarding games.
+ Release_Year - The year the game had came out.
+ Associated_Companies - The companies who developed and published the game. This information will be populated using a combination of the association table and the IGDB API.
+ Associated_Genres - The genres associated with the game. Like companies, the information  is populated using an associated table with the data retrieved from the IGDB API.
+ Associated_Platforms - The platforms the game was released on. This information is populated using a combination of the association table for platforms and games and the IGDB API.

## Genre Table

The table which corresponds genre names to a specific genre ID.

### Parameters

+ Genre_id - The ID of the genre which acts as the primary key.
+ Genre_Name - The name of the genre.

## Platform Table

The table which stores the platform names with a platform ID.

### Parameters
+ Platform_id - The ID for the platform which is also the primary key.
+ Platform_Name - The name of the platform.

## Game to Company Association Table

The association table will be the link for the many-to-many relationships between games and companies.

### Parameters

+ Game_id - The ID of the game associated with this relationship.
+ Company_id - The ID of the company associated with this game.

## Game to Genre Association Table

The association table will be link for the many-to-many relationships between games and genres.

### Parameters
+ Game_id - The ID of the game associated with this relationship.
+ Genre_id - The ID of the genre associated with this game.

## Game to Platform Association Table

The association table will be link for the many-to-many relationships between games and platforms.

### Parameters
+ Game_id - The ID of the game associated with this relationship.
+ Platform_id - The ID of the platform associated with this game.