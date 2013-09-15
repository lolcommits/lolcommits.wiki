Lolcommits has several plugins that perform additional work on your lolcommit image after it has been captured.  To see a list of available plugins or configure them use the following commands:

    lolcommits --plugins
    lolcommits --config
    # OR
    lolcommits --config -p plugin_name

Set the enabled flag to true or false to turn a plugin on or off.  You can always check the current lolcommits configuration file for your repository (stored at ~/.lolcommits/repo_name/config.yml) with this command;

    lolcommits --show-config

### loltext

The default plugin that puts the lolcommit messages on top of the images.  If you want naked images, disable this.


### tranzlate 

TRANZLATE YOAR COMMIT_MSG TO LOLSPEKK to enable:

    lolcommits --config -p tranzlate` and set enabled to `true

### lol_twitter

Sends your commit images and messages to Twitter. To enable run:

    lolcommits --config -p twitter` and set enabled to `true`

Then on your next, you will be asked to open your browser (with the link shown), and then enter the pin to authenticate with Twitter.  This saves the access_key and token to your lolcommits config file.

*NOTE*: if you enable it for another repository, at this current time you may want to copy the yaml credentials so twitter does not de-authorize the connection.  Unless you plan to use 1 twitter account per repository.  (in $HOME/.lolcommits/$REPOSITORY_NAME/config.yml)

### uploldz

Upload your lolcommits to a remote server via an HTTP `POST` request for central storage and/or more lolz.

The request will include the image under the key `file`, and the repository it came from under `repo`. Useful for teams who want to share their lolcommits with each other! To enable, run:

    lolcommits --config -p uploldz

Set an `endpoint` (the URL of where you want to send the POST request) and `enabled` to `true`.

### Disabling Plugins

* `lolcommits --config`
* `Name of plugin to configure:` type `loltext` (for example) and hit enter
* `enabled:` type `false` to disable and hit enter