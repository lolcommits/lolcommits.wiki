 * *loltext:* default plugin that puts the lolcommits on top of the images.  if you want naked images, disable this.

 * *statsd:* used for some basic accounting of how often lolcommits is used.  only sends an occasional UDP packet, with no identifiable data, but if this bothers you, you can disable this plugin.

 * *tranzlate:* TRANZLATE YOAR COMMIT_MSG TO LOLSPEKK - do 
   `lolcommits --config -p tranzlate` and set enabled to `true`.

 * *lol_twitter:* Lol Twitter Plugin (appears in 0.3.2.pre1) - Sends your commit images and messages to twitter.
   `lolcommits --config -p lol_twitter` and set enabled to `true`.
  * On the first commit with lol_twitter enabled, it will require you to open your browser to the link it gives you, and then enter the pin in to completely the authentication with twitter.  This will save the access_key and token to the lolcommits yaml file.
   * NOTE: if you enable it for another repository, at this current time you may want to copy the yaml credentials so twitter does not de-authorize the connection.  Unless you plan to use 1 twitter account per repository.  (in $HOME/.lolcommits/$REPOSITORY_NAME/config.yml)

 * *uploldz:* Upload your lolcommits to a remote server via `POST` request for central storage and/or more lolz. The request will include the image under the key `file`, and the repository it came from under `repo`. Useful for teams who want to share their lolcommits with each other! To enable, run `lolcommits --config -p uploldz`, set `endpoint` to the URL of where you want to send them, and set `enabled` to `true`.