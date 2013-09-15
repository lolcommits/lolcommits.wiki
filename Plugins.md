Lolcommits currently has **6 plugins** that (when enabled) perform additional work on your lolcommit image after capturing.  To see a list of the available plugins or configure them use the following commands:

    lolcommits --plugins
    lolcommits --config
    # OR
    lolcommits --config -p plugin_name

Set the enabled flag to `true` or `false` to turn a plugin *ON* or *OFF*.  You can always check the current lolcommits configuration file (per repository and stored at ~/.lolcommits/repo_name/config.yml) with this command;

    lolcommits --show-config
    # OR
    lolcommits -sc

And now... the plugins!

### loltext

This is the default plugin that puts the git commit message on top your lolcommit images.  If you want naked images, disable this.

### twitter

Sends your commit images and messages to Twitter. To enable run:

    lolcommits --config -p twitter` and set enabled to `true`

Then on your next, you will be asked to open your browser (with the link shown), and then enter the pin to authenticate with Twitter.  This saves the access_key and token to your lolcommits config file.

*NOTE*: if you enable it for another repository, at this current time you may want to copy the yaml credentials so twitter does not de-authorize the connection.  Unless you plan to use 1 twitter account per repository.  (in $HOME/.lolcommits/$REPOSITORY_NAME/config.yml)

### dot_com

TBA.

### tranzlate 

TRANZLATE YOAR COMMIT_MSG TO LOLSPEKK to enable:

    lolcommits --config -p tranzlate` and set enabled to `true

### uploldz

Upload your lolcommits to a remote server via an HTTP `POST` request for central storage and/or more lolz.

The request will include the image under the key `file`, and the repository it came from under `repo`. Useful for teams who want to share their lolcommits with each other! To enable, run:

    lolcommits --config -p uploldz

Set an `endpoint` (the URL of where you want to send the POST request) and `enabled` to `true`.

### lolsrv

TBA.