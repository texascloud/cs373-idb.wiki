## Front-End
![ReactJs](https://www.toptal.com/uploads/blog/category/logo/291/react.png)

+ **[ReactJS](http://facebook.github.io/react/)** - ReactJS allows html to be populated in Javascript. By using a div id, ReactJS is able to update the div in the HTML with the actual contents. This HTML content is currently static, but once it is hooked up to the Python backend, we will pull information from the IGDB API in order to populate tables, game information, and much of the website.

![Bootstrap](http://i2.wp.com/wptavern.com/wp-content/uploads/2014/02/bootstrap.png)

+ **[Bootstrap](http://getbootstrap.com/)** - Bootstrap provides our website with an easy way to set up our grids. Eventually, there will be more usage out of tools such as Bootstrap in order to make the design of our website clean but functional.

## Back-End

+ **[Flask](http://flask.pocoo.org/)** - According to <http://flask.pocoo.org/> and <http://jinja.pocoo.org/>, Flask uses the Jinja Python engine in order to run Python code in a hosting framework. 

## Embedding-Media Services

+ **Images** - Images are used in the games, companies, and years pages. These pages will have future services added, including social network integration.

## APIs Used and Documentation

![Apiary](http://cdn-metalogo.pearltrees.com/a2/bb/a2bb062b85158eff25d9efc437fd6aa4-pearlsquare.jpg?v=2)

+ **[Apiary](https://apiary.io/)** - Apiary allows us to document our REST API that we will be building for the website. As our website uses the IGDB REST API, it is important to provide others with the ability to get information from our website.

+ **[IGDB](https://www.igdb.com/api)** - IGDB provides a free API filled with a large amount of information around games. The API has a 10,000 requests per day limit, and the number of objects returned cannot be greater than 25, though they have an "offset" you can supply. 

## Database Modeling

+ **[Flask SQLAlchemy](http://flask-sqlalchemy.pocoo.org/2.1/)** - Flask SQLAlchemy gives us the ability to represent databases in Python using an easy class framework. This version is a port of the real [SQLAlchemy](http://www.sqlalchemy.org/).

![MySQL](http://www.mysql.com/common/logos/logo-mysql-170x115.png)
+ **[MySQL](http://www.mysql.com)** - MySQL is the relational database management we use to create our relations.

## Data Modeling

+ **[yUML](http://yuml.me/)** - With yUML we were able to diagram the data that we will be using for our website. We represent each category with a model, and we have a table to connect many-to-many relationships between games and companies. This tool makes it easier to visualize the data and the interactions between the various objects.

## Server and Hosting

![Rackspace](http://ddf912383141a8d7bbe4-e053e711fc85de3290f121ef0f0e3a1f.r87.cf1.rackcdn.com/Rackspace_Cloud_Company_Logo_250x250.jpg)

+ **[Rackspace](http://www.rackspace.com/)** - Rackspace is the means by which we are hosting our website. Rackspace provides the computing server power we need for the website to be constantly online.

![Docker](https://www.cloudwatt.com/fr/images/applications/logos/docker.png)

+ **[Docker] (https://www.docker.com/)** - Docker allows our website to be held in a self-contained environment known as a container. Using Docker/Carina along with Rackspace lets us host the website. There are many ways to use Docker; our simplified approach treats it similar to a VM.

## Continuous Integration

![Travis CI](http://tattoocoder.azurewebsites.net/content/images/2015/11/travis-logo.png)

+ **[Travis CI](https://travis-ci.org/)** - Travis CI's continuous integration means that whenever our code is pushed to GitHub, it is tested in a virtual environment. Continuous integration will give us a constant check for our code, and when Travis reports a successful run, we can merge with the master branch and push those changes.

## Collaboration

![Slack](https://int-dir.s3.amazonaws.com/uploads/2316_2316_huge-slack-logo-with-transparency.png)

+ **[Slack](https://slack.com/)** - Slack is a collaboration tool that works well with software development. By hooking Slack with our repository, we get constant reminders when code is pushed. It also allows us to easily communicate in a group environment with multiple "channels" of communication. 

![Github](http://mindthegab.com/wp-content/uploads/2014/07/Github_logo.jpg)

+ **[Github](https://github.com/)** - GitHub provides a hosting location for our repository as well as this wiki. Combined with Slack and Apiary, GitHub becomes a very strong tool for coordinating issues, maintaining code, and working with a team.

## Other

![Postman](https://beta.getpostman.com/images/postman-logo-variant.141b24c.png?dateline=1435599173)

+ **[Postman](https://www.getpostman.com/)** - Postman makes it easy to test the REST API of IGDB.com with a simple interface. By attaching the API key for IGDB to our requests, Postman is able to retrieve the JSON in a good format for reading. Postman will be even more useful once we implement our REST API.