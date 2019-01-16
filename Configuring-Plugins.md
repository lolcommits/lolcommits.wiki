Lolcommits has a collection of plugins that can perform additional work on your lolcommit before and/or after capturing. All plugins are packaged and installed as gems. To list currently installed plugins use:

    lolcommits --plugins

### Enabling and setting options

You can enable, configure or disable a plugin with the `--config` option:

    lolcommits --config
    # or
    lolcommits --config -p {plugin-name}

Set the enabled flag to `true` or `false` to turn a plugin *ON* or *OFF*. Uninstalling the plugin gem also disables it (but does retain the plugin configuration, should you wish to install it again in the future).

You can always check the repo's current configuration file (at `$HOME/.lolcommits/$REPOSITORY_NAME/config.yml`) with this command:

    lolcommits --show-config
    # OR
    lolcommits -sc

To update a plugin, just install the latest gem version.

### Developing your own plugin?

Follow [this guide](https://github.com/lolcommits/lolcommits-sample_plugin#developing-your-own-plugin) at the Lolcommits Plugin Sample README. If you do create a new plugin, add it to the list below!

### And now.. the plugins!
#### Sample Plugin
* [sample plugin](https://github.com/lolcommits/lolcommits-sample_plugin)

#### Integrations
* [twitter](https://github.com/lolcommits/lolcommits-twitter)
* [slack](https://github.com/lolcommits/lolcommits-slack)
* [tumblr](https://github.com/lolcommits/lolcommits-tumblr)
* [hipchat](https://github.com/lolcommits/lolcommits-hipchat)
* [yammer](https://github.com/lolcommits/lolcommits-yammer)
* [flowdock](https://github.com/lolcommits/lolcommits-flowdock)
* [protonet](https://github.com/lolcommits/lolcommits-protonet)

#### Image Manipulation
* [lolglitch](https://github.com/tooluser/lolcommits-glitch) - Glitch it up, yo.

#### Text Manipulation
* [loltext](https://github.com/lolcommits/lolcommits-loltext)
* [tranzlate](https://github.com/lolcommits/lolcommits-tranzlate)

#### Servers & Hosting
* [dotcom](https://github.com/lolcommits/lolcommits-dotcom)
* [uploldz](https://github.com/lolcommits/lolcommits-uploldz)
* [lolsrv](https://github.com/lolcommits/lolcommits-lolsrv)

#### Other
* [term output](https://github.com/lolcommits/lolcommits-term_output)
