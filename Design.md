# REST API
## Purpose
The purpose of the RESTful API for the Games Observatory is to provide users a way to access website content through a series of GET requests. Currently, there are three pillars of content for the website: games, companies, and timeline, and each pillar has two endpoints: all or specific.

## Games
### All Games Endpoint
+ **URL:** findgamesfor.me/api/games
+ **Parameters:** None 
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list of year information from the website in JSON file format.

*Sample Response:*

```
[
  {
    " Game": "Thief II: The Metal Age",
    "Companies": [
      "Eidos Interactive",
      "Square Enix",
      "Looking Glass Studios"
    ],
    "Genres": [
      "Shooter"
    ],
    "Platforms": [
      "Microsoft Windows"
    ],
    "Rating": 9.13,
    "Year": 2000,
    "game_id": 1
  },
  {
    " Game": "Thief: The Dark Project",
    "Companies": [
      "Looking Glass Studios",
      "Eidos Interactive",
      "Square Enix"
    ],
    "Genres": [
      "Shooter"
    ],
    "Platforms": [
      "Microsoft Windows"
    ],
    "Rating": 8.39,
    "Year": 1998,
    "game_id": 2
  },
  {
    " Game": "Thief: Deadly Shadows",
    "Companies": [
      "Ion Storm",
      "Eidos Interactive",
      "Square Enix"
    ],
    "Genres": [
      "Shooter"
    ],
    "Platforms": [
      "Microsoft Windows",
      "Xbox"
    ],
    "Rating": 8.04,
    "Year": 2004,
    "game_id": 3
  }
]
```

### Specific Game Endpoint
+ **URL:** findgamesfor.me/api/games/{id}
+ **Parameters:** id of the game
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a specific game from the website in JSON file format.

*Sample Response:*

*Note: Assuming id = 1*
```
[
  {
    "companies_to_url": [
      {
        "name": "Eidos Interactive",
        "url": "/companies/4"
      },
      {
        "name": "Square Enix",
        "url": "/companies/26"
      },
      {
        "name": "Looking Glass Studios",
        "url": "/companies/3"
      }
    ],
    "game_id": 1,
    "genres": [
      "Shooter"
    ],
    "image_url": "https://res.cloudinary.com/igdb/image/upload/t_cover_small/qagoforxr6tofvpmgy9g.png",
    "name": "Thief II: The Metal Age",
    "platforms": [
      "Microsoft Windows"
    ],
    "rating": 9.13,
    "year": 2000
  }
]
```
## Companies
Companies include both the developers who make games and the publishers who distribute them. Indie studios will not have a publisher.

### All Companies Endpoint
+ **URL:** findgamesfor.me/api/companies
+ **Parameters:** None
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list of all companies from the website in JSON file format.

*Sample Response:*

```
[
  {
    " Company": "Electronic Arts",
    "Average Rating": 7.79,
    "Number of Games Developed": 0,
    "Number of Games Published": 11,
    "Year Founded": 1982,
    "company_id": 1
  },
  {
    " Company": "BioWare",
    "Average Rating": 8.6,
    "Number of Games Developed": 6,
    "Number of Games Published": 0,
    "Year Founded": 1995,
    "company_id": 2
  }
]
```

### Specific Company Endpoint
+ **URL:** findgamesfor.me/api/companies/{id}
+ **Parameters:** id of the company
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a specific company from the website in JSON file format.

*Sample Response:*

*Note: Assuming id = 2*
```
[
  {
    "avg_rating": 8.6,
    "company_id": 2,
    "games_to_url": [
      {
        "name": "Baldur's Gate",
        "url": "/games/5"
      },
      {
        "name": "Baldur's Gate II: Shadows Of Amn",
        "url": "/games/6"
      },
      {
        "name": "Jade Empire: Special Edition",
        "url": "/games/10"
      },
      {
        "name": "Mass Effect",
        "url": "/games/73"
      },
      {
        "name": "Mass Effect 2",
        "url": "/games/74"
      },
      {
        "name": "Mass Effect 3",
        "url": "/games/75"
      }
    ],
    "image_url": "https://res.cloudinary.com/igdb/image/upload/t_thumb/kxhml6iozkzgm2ewt0lo.png",
    "name": "BioWare",
    "num_developed": 6,
    "num_published": 0,
    "year": 1995
  }
]
```
## Timeline
The timeline is a representation of games over a period of years.

### All years
+ **URL:** findgamesfor.me/api/years
+ **Parameters:** None
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve a list of information about years.

*Sample Response:*


```
[
  {
    " Year": 1955,
    "Average Rating": null,
    "Most popular genre": null,
    "Number of Companies Founded": 1,
    "Number of Games": 0
  },
  {
    " Year": 1979,
    "Average Rating": null,
    "Most popular genre": null,
    "Number of Companies Founded": 2,
    "Number of Games": 0
  },
  {
    " Year": 1980,
    "Average Rating": null,
    "Most popular genre": null,
    "Number of Companies Founded": 1,
    "Number of Games": 0
  },
  {
    " Year": 1982,
    "Average Rating": null,
    "Most popular genre": null,
    "Number of Companies Founded": 4,
    "Number of Games": 0
  },
  {
    " Year": 1983,
    "Average Rating": null,
    "Most popular genre": null,
    "Number of Companies Founded": 2,
    "Number of Games": 0
  },
  {
    " Year": 1984,
    "Average Rating": null,
    "Most popular genre": null,
    "Number of Companies Founded": 1,
    "Number of Games": 0
  }
]
```

### Specific Timeline
+ **URL:** findgamesfor.me/api/years/{year}
+ **Parameters:** year
+ **Type of Request:** GET 
+ **Description:** Allows the user to retrieve specific information about a year.

*Sample Response:*

*Note: Assuming startYear = 1990*

```
[
  {
    "avg_rating": 8.96,
    "companies_to_url": [
      {
        "name": "Looking Glass Studios",
        "url": "/companies/3"
      },
      {
        "name": "Eidos Interactive",
        "url": "/companies/4"
      }
    ],
    "games_to_url": [
      {
        "name": "The Secret of Monkey Island",
        "url": "/games/60"
      }
    ],
    "most_popular_genre": "Adventure",
    "num_games": 1,
    "year_id": 1990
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