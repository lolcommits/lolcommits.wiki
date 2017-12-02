Lolcommits currently has a collection of plugins that (when enabled) perform additional work on your lolcommit before and/or after capturing. 

Until recently, all plugins lived inside the main lolcommits gem. We are in the
process of extracting them to individual gems. For [gem
plugins](https://github.com/search?q=topic%3Alolcommits-plugin+org%3Alolcommits&type=Repositories), you'll need
to install the gem first:

    [sudo] gem install lolcommits-plugin-sample

To list available/installed plugins use:

    lolcommits --plugins

Plugins can be easily enabled, configured or disabled with the `--config`
option:

    lolcommits --config
    # or
    lolcommits --config -p loltxt

Set the enabled flag to `true` or `false` to turn a plugin *ON* or *OFF*.  

**NOTE**: You **must** answer `true`/`false` (or `yes`/`no`) for the plugin's `enabled` option to be set correctly.  Anything other than `true` or `yes` will cause the plugin to remain *disabled*.

You can always check the current lolcommits configuration file (per repository and stored at $HOME/.lolcommits/$REPOSITORY_NAME/config.yml) with this command:

    lolcommits --show-config
    # OR
    lolcommits -sc

And now... the plugins!

### [loltext](https://github.com/lolcommits/lolcommits-loltext)

The default plugin that overlays your git commit message onto the lolcommit capture. You can adjust the font, color, size and position of text on your lolcommit. Both sha and commit message options can be set with:

    gem install lolcommits-loltext # optionally update the plugin first 
    lolcommits --config -p loltext

Read [how to configure loltext](https://github.com/lolcommits/lolcommits-loltext#configuration) for full details on all styling options. 

**NOTE**: If you want naked images, disable this plugin.

### [tranzlate](https://github.com/lolcommits/lolcommits-tranzlate)

TRANZLATE YOAR COMMIT MSG TO LOLSPEKK - U CAN HAZ ENABLEZ WITH:
   
    gem install lolcommits-tranzlate
    lolcommits --config -p tranzlate
    # and set enabled to `true`

### [twitter](https://github.com/lolcommits/lolcommits-twitter)

Tweets your lolcommit images (and message) to Twitter. Install and enable with:

    gem install lolcommits-twitter
    lolcommits --config -p twitter
    # and set enabled to `true` and authenticate with Twitter

You'll be asked to open your browser to generate a new authentication PIN. Enter the PIN when prompted. This saves a Twitter access_key and token to your lolcommits config file.  Your next lolcommits will be tweeted.

*NOTE*: if you enable this plugin for another repository you may want to copy the yaml credentials too (so Twitter does not de-authorize the connection).

### [slack](https://github.com/lolcommits/lolcommits-slack)

Sends your commit images to one (or more) Slack channels. First ensure you are logged into [Slack](https://slack.com) in your browser. Then to configure and enable the plugin run:

    lolcommits --config -p slack

This plugin uses Slack [legacy tokens](https://api.slack.com/custom-integrations/legacy-tokens) for
authentication. Create (or grab) them [here](https://api.slack.com/custom-integrations/legacy-tokens). Or register a new 'Slack Application' and use the OAuth token from that. 

After setting your token, set the channels you'd like to post to. Unfortunately you'll need to use the channel ID (rather than channel name). You can grab these by sending [this request](https://api.slack.com/methods/channels.list/test) and scanning the JSON response.

That's it! Your next lolcommit will appear in the Slack channel(s) for all to see.

### [dotcom](https://github.com/lolcommits/lolcommits-dotcom)

[lolcommits-dot-com](http://lolcommits-dot-com.herokuapp.com) is web app hosting lolcommits for multiple repositories! You can signup for free via GitHub authentication.  

From the top menu, click 'New Repo' (and give your repository a name). Then click '[Account Info](http://lolcommits-dot-com.herokuapp.com/users/account)' to see the keys you'll need to configure the gem;

    # cd to your local lolcommits enabled repo and type
    lolcommits --config -p dotcom

    enabled: [true or false]
    api_key: [API Key]
    api_secret: [API Secret]
    repo_id: [Repo External Id]

Now all future lolcommits in this repo will be uploaded to the [lolcommits-dot-com](http://lolcommits-dot-com.herokuapp.com) app. The app itself has been open-sourced and lives on [GitHub](https://github.com/lolcommits/lolcommits-dot-com), pull-requests are welcome!

### [uploldz](https://github.com/lolcommits/lolcommits-uploldz)

Uploads your lolcommits to any remote server with an HTTP POST request. For central storage and/or more lolz.

The request will include the image under the key `file`, and the repository it came from under `repo`. Useful for teams who want to host their own lolcommits and share with each other! To enable, run:

    lolcommits --config -p uploldz

Set an `endpoint` (the URL of where you want to send the POST requests) and `enabled` to `true`.

### [lolsrv](https://github.com/lolcommits/lolcommits-lolsrv)

[lolsrv](https://github.com/eteubert/lolsrv) is a small Rest-ful Sinatra app you can host to show off your lolcommits. It uses mongodb and can be easily hosted on Heroku. Configure the plugin to upload and sync with the following:

    lolcommits --config -p lolsrv

Specify the server's host name (e.g. http://mylolsrv.com), and set `enabled` to `true`.

### [term_output](https://github.com/lolcommits/lolcommits-term_output)

Outputs the lolcommit image on the terminal command line immediately after capturing. Currently only [iTerm2](https://www.iterm2.com/documentation-images.html) supports this.

    lolcommits --config -p term_output


### [tumblr](https://github.com/lolcommits/lolcommits-tumblr)

A simple plugin to post to your [Tumblr](http://tumblr.com). Configure it with a Tumblr access token and secret. This plugin's config will guide you through the process.

    lolcommits --config -p Tumblr


### [hipchat](https://github.com/lolcommits/lolcommits-hipchat)

Plugin to post to a [HipChat](https://www.hipchat.com) chat room. The plugin will walk you through configuring which room to post to.

    lolcommits --config -p hipchat


### [yammer](https://github.com/lolcommits/lolcommits-yammer)

Automatically post a status message to your [Yammer](https://about.yammer.com) organization with the commit message and lolcommit image.

    lolcommits --config -p yammer

You will be asked to confirm access for this plugin at [Yammer](https://yammer.com) (link opens automatically).


### [flowdock](https://github.com/lolcommits/lolcommits-flowdock)

Plugin to post to a [FlowDock](https://www.flowdock.com) chat room. The plugin will walk you through getting an access token and configuring which room to post to.

    lolcommits --config -p flowdock


### [protonet](https://github.com/lolcommits/lolcommits-protonet)

This plugin allows you to push lolcommits to a [Protonet](https://protonet.com/) box. The captured commit image is uploaded with a randomly generated message that includes the commit sha and branch name.

You should follow the API documentation found on your box under Help/"Protonet REST API" to get an API token. Enable and configure this plugin with:

    lolcommits --config -p protonet

### Developing your own plugin?

Follow [this simple guide](https://github.com/lolcommits/lolcommits-plugin-sample#developing-your-own-plugin) at the Lolcommits Plugin Sample README.