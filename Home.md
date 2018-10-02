Welcome to the Final_Project-1v1 wiki!

* 1v1 basketball games will occur

* 4 user types: Player, Referee, admin, Viewer, media

* Steps
  * someone initiates a game and invites the other users (2 players, referee).  Stretch goal: external game: drop pin on map and have external players join.
  * Referee has his own view where he can add points to either player (maybe have +1, +2, buttons).  
  * Winner: 15 points win by 2

* Points
  * each participant receives points per game.  Everyone gets 1 point per game, except the winner, who gets 5.  If a video gains popularity, each participant in that game gets extra points.  Maybe 1 extra point per 25 likes.  
  * Media person who uploads media gets 1 point.  

* Views
  * Home page with login
  * Feed of pics and videos, sorted by day, newest first, by popularity (# of likes).  
  * Game Screen - really just need 1 view for the score keeper.
  * Post Game Screen - Can view final score, and allow upload of media.  
  * Profile Screen - Shows player_tag, stats (wins, losses, score keeping, refereeing, popularity), zip code, birthday, profile_picture
  * Overall Stats Screen - tracks all stats for all players.  Location, age, filters
  
* Models
  * Users - id, email address, password, player_tag, wins, losses, score_keeping, points, zip_code, profile_picture, birthday
  * Games - id, player 1, player 2, referee, winner, game_DateTime, completed, location (court_id or general location)
  * Media - id, path, type (is this necessary, or just use extension type?), likes, upload_datetime

* Future
  * 1st - add media (pics and videos)
  * Figure out way of tagging individual players, not just the media itself.
  * Comments on media
  * Comments on profiles (and ability to flag_inappropriate those comments.  Profile owner may be able to remove items as well).
  * Ability to upload from phone
  * Ability to take video/pictures from within App
  * social media
  * player attributes with ability to grow
  * GPS for location to find local games, etc.
  * Admin - review inappropriate content (flagged media)
  * age verification (through facebook).  Needs to be over 13 years old. https://en.wikipedia.org/wiki/Children%27s_Online_Privacy_Protection_Act
  * oath2 via facebook
  * map to see local court
  * wait list on court
  * Be court king of a court once you hit 100 wins, etc.