### I'm getting images that are plain black, with the commit message over them?
Your camera may need more time to warm up.  Try adjusting the `LOLCOMMITS_DELAY` variable to add a time delay in seconds.

### How do I customize which device is used on Linux?
There is not currently an option for this, but it's pretty easy to change the code.  Open `lib/lolcommits.rb` and find the `mplayer` command.  It should look like:

      _, r, _ = Open3.popen3("mplayer -vo jpeg:outdir=#{tmpdir} -frames #{frames} tv://")

Add the `-tv device=<device>` option.  So, if you wanted it to use `/dev/video1`, you would make it look something like:

      _, r, _ = Open3.popen3("mplayer -vo jpeg:outdir=#{tmpdir} -tv device=/dev/video1 -frames #{frames} tv://")
  
  
### How can I get it to work with RVM?
For now, you'll have to open up .git/hooks/post-commit and edit it manually after enabling lolcommits for each project.  Where it currently reads:

      #!/bin/sh

It should instead read:

      #!/usr/bin/env bash
      source "$HOME/.rvm/scripts/rvm" # or "/etc/rvmrc" if you have a system-wide installation
      rvm use 1.9.3-p194 # or whichever gemset you want to use
  
  
### When it tries to install rmagick as a dependency, I get this error: "Perhaps you should add the directory containing `MagickCore.pc'".

Follow the instructions [here](http://superuser.com/questions/361435/i-have-compiled-imagemagick-on-my-centos-and-rmagick-wont-install) as modified with the correct paths for your machine. For instance, Homebrew installed ImageMagick in /usr/local/Cellar/imagemagick/6.7.5-7/ for this author.


### How do I customize which directory to save images into?

Set the environment variable `LOLCOMMITS_DIR` when invoking lolcommits. To do this, edit the .git/hooks/post-commit hook to look something like the following:

    LOLCOMMITS_DIR=/path/to/.lolcommits lolcommits --capture

### Solved Install imagemagick link to jpeg module error

Make sure you installed Xcode 4.6.x before using homebrew cli to install imagemagick. Then update homebrew

    brew update

When you install imagemagick via homebrew, and show message below,

    Warning: Could not link jpeg. Unlinking...
    Error: The `brew link` step did not complete successfully
    The formula built, but is not symlinked into /usr/local
    You can try again using `brew link jpeg'

follow the Steps,

    brew rm jpeg
    brew install jpeg
    brew link --overwrite jpeg

After all, try to install lolcommits again

    [sudo] gem install lolcommits

Try the shell solution [here](https://gist.github.com/clonn/d60544e8eebe978bb537)