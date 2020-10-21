Imagine that the project has been implemented as a web app. This would be the experience of a player playing the game:
1. Register for a player account and login.
    * Players would have an account to keep track of metrics (such as games played, most common ads seen, achievements and so on).
    * This would also allow us to evaluate the game-play over an extended period of time.
2. Access the dashboard to see profile metrics and achievements.
    * Various different options for the dashboard, try to include metrics that are relevant for evaluation
    * Players should potentially have the option to delete their account.
    * Therefore, the dashboard section would act as a profile section as well.
3. Find game through the "Play" section.
    * A good idea is to include different game modes before finding game (single-player, multi-player, etc)
    * The technical details are yet to be considered but this is my thought so far:
        * Have an available lobbies attribute which would contain all lobbies available for joining
        * If there are no available lobbies or they are all full, the first time a user searches for a game, one would be created
        * The rest of the players would then be put in this newly created lobby.
4. When game is found, players are put in a lobby. Here they can chat with each other.
    * There should also be a helpful message indicating state of the game (if players are ready, any errors)
    * Players should be able to start the game when minimum number of users have joined the lobby. However, they must all indicate readiness. 
5. Players indicate that they are ready.
    * When all players are ready, the start game button becomes available and the game can be started.
    * Other options in the lobby include leaving the lobby and perhaps viewing the profile of other players.
    * The players should be given an option to vote on a category or given one randomly.
6. Game starts.
    * I will assume that we have a way of knowing what ads the user is currently seeing (very challenging).
    * Players would then visit pages in order to get delivered an ad in the category specified.
    * The strategies for winning are therefore entirely up to the users.
7. Winner identified, post game summary.
    * When the first player sees an ad in the specified category, the game should end.
    * Players would then be redirected to a summary of the game.
    * This summary will include the winning player, time elapsed and perhaps a picture of the relevant advert.
8. Return to home page (Play section).
    