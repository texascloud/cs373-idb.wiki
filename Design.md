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
        "consoles":[  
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
        "consoles":[  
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
        "consoles":[  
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

# Models

![yUML](http://yuml.me/662ee5ae)