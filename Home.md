Welcome to the Final_Project-1v1 wiki!

* 1v1 basketball games will occur

* 4 user types: Player, Score Keeper, Referee, admin

* Steps
  * someone initiates a game and invites the other users (2 players, score keeper, referee)
  * Score Keeper has his own view where he can add points to either player (maybe have +1, +2, +3 buttons).  
  * Referee takes video and pictures, for now outside the app then uploads.  He calls fouls, etc but this is not tracked in the game yet. (Do we really need both?  Maybe combine ScoreKeeper/Referee).

* Points
  * each participant receives points per game.  Everyone gets 1 point per game, except the winner, who gets 2.  If a video gains popularity, each participant in that game gets extra points.  Maybe 1 extra point per 25 likes.  

* Views
  * Home page with login
  * Feed of pics and videos, sorted by day, newest first, by popularity (# of likes).  
  * Game Screen - really just need 1 view for the score keeper.
  * Post Game Screen - Can view final score, and allow upload of media.  
  * Profile Screen - Shows app tag, stats (wins, losses, score keeping, refereeing, popularity)
  * Overall Stats Screen - tracks all stats for all players.
  * Admin - review inappropriate content (flagged media)
  
* Models
  * Players - id, email address, password, player_tag, wins, losses, referees, score_keeping, points
  * Games - id, player 1, player 2, referee, score_keeper, winner, game_DateTime, completed (should we have completed, or just delete/not save games that don't finish)
  * Media - id, path, type (is this necessary, or just use extension type?), likes, flag_inappropriate, flag_removed, upload_datetime

* Future
  * Figure out way of tagging individual players, not just the media itself.
  * Comments on media
  * Comments on profiles (and ability to flag_inappropriate those comments.  Profile owner may be able to remove items as well).
  * Ability to upload from phone
  * Ability to take video/pictures from within App