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
