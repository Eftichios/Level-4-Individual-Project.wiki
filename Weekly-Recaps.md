## Week 1

### What I have done:
* Read about how ad targeting and ad profiling works.
* Researched about different technologies that might be used to implement the game (concluded on using PERN stack).
* Tried to "play" the game manually with no success.

### Challenges identified:
* Tried to see an ad about monitors with no success. Tried visiting different websites and forums for about 15 minutes.
* Possibly need a fresh browser/Facebook account to play the game properly (previous history would affect current ads).

## Week 2

### What I have done:
* Read research papers about seamfull and seamless design given by supervisor.
* Looked at blacklight and Facebook data.
* Looked at online multiplayer game using javascript (socket.io).
* Looked at ad targeting and cookies.

### Challenges identified:
* Does not seem to be a way to get Facebook data through an API.
* Was not able to use blacklight's API from Postman (Unknown error).
* Ensure communication between players is secure.

## Week 3

### What I have done:
* Organised research papers in Mendeley.
* Explored Facebook's Graph API to determine whether it can be used in the project.
* Explored blacklight's source code.
* Started looking at a high level design.

### Challenges identified:
* Creation of fresh Facebook/Browser accounts.
* No way to get ad categories through the Graph API.
* Blacklight takes some time to return trackers, game should be in real time if possible.

## Week 4

### What I have done:
* Web scraping using vanilla javascript.
* Created two different designs for evaluation (wireframe prototypes using Figma).
* Created a survey to evaluate the designs.

### Challenges identified:
* Advert categorisation. The only data we have for an ad is the picture and some ad slogan.
* Accessing the DOM of all websites the user visits (or Facebook pages).
* Consistently and efficiently locate all ads on any given Facebook page (is this testable?)

## Week 5

### What I have done:
* Evaluated survey results
* Created fresh Facebook account and explored how ad interests progress (no success)
* Looked at Facebook fake account detection
* Tried to set up a web proxy to reserve html content received through a headless browser

### Challenges identified:
* Participants in the survey stated that the would not play the game if there was no automatic detection of ads.
* The fresh Facebook account does not get any sponsored content (ads) and the ad interest categories are empty.
* Re-serving Facebook through the web server breaks links and authentication.

## Week 6

### What I have done:
* Created User Stories
* Created backlog with issues related to development
* Tried to create fresh Facebook accounts
* Came up with a plan for an alternative approach (in case all else fails)
* Started Development (basic code structure, react component diagram)
* Looked at chrome extensions

### Challenges identified:
* The fresh Facebook accounts were disabled instantly. Probably due to violating some of Facebook's Community Standards.
* The idea is to use a chrome extension to monitor web traffic. Is this acceptable? Will we be able to release it so that users can install it?
* More issues will be added to the backlog as the project progresses.

## Week 7

### What I have done:
* Looked at HAR files
* Front-end development for lobby and dashboard
* Build a chrome extension that can count ads
* Set up a REST API for communication between server and extension

### Challenges identified:
* Chrome extension makes chrome slow, probably due to the fact that we intercept all requests and try to match the urls in a huge list.
* Chrome extension approach means that players will be limited to using chrome.
* Identifying the location that a request was made to proves difficult.

## Week 8

### What I have done:
* Tried to get advert images out of network requests
* Game-play prototype designs for three different game modes
* Created survey for evaluating the game-play prototypes

### Challenges identified:
* Images pulled out of network requests are not always adverts. Sometimes they are logos or pixels (1x1 images intended to track users). Therefore we need a way to ensure that we only get advert images and nothing else.
* Same challenges with classifying an image. The idea is to categorise the images into different industries (e.g technology, education, beauty, etc.). We can try to train a model to do this.
* Even though we can identify a "tracking request", in some cases we have no additional information about the organisation that made the request.
* We need a way to dynamically create game components out of the information we have about the organisations.

## Week 8

### What I have done:
* Tried to get advert images out of network requests
* Game-play prototype designs for three different game modes
* Created survey for evaluating the game-play prototypes

### Challenges identified:
* Images pulled out of network requests are not always adverts. Sometimes they are logos or pixels (1x1 images intended to track users). Therefore we need a way to ensure that we only get advert images and nothing else.
* Same challenges with classifying an image. The idea is to categorise the images into different industries (e.g technology, education, beauty, etc.). We can try to train a model to do this.
* Even though we can identify a "tracking request", in some cases we have no additional information about the organisation that made the request.
* We need a way to dynamically create game components out of the information we have about the organisations.

## Week 9

### What I have done:
* Refined game designs and survey
* Evaluated survey
* Designed ER diagram
* Looked for URL classification APIs

### Challenges identified:
* From the survey responses it seems like the game-play is not engaging enough to keep players in our game. There is not much that can be done about this, we use what we have.
* URL classification APIs are not free and they are quite expensive, we might need to think of different ways to classify adverts.

## Week 10

### What I have done:
* Break from project to finish deadlines
* Wrote sql commands for creating database and tables

## Week 11

### What I have done:
* Authorisation and authentication
* Database creation and populating tables with dummy data
* Front-end development
* Rough game-play for a single user for the Race game mode

### Challenges identified:
* Chrome extension makes loading of pages slow due to the way it identifies third party tracking requests. Need to find another way to identify ad trackers, possibly by using a look up table
* Notifying the web app that the game has finished is proving to be a bit challenging. It can be done using websockets.


