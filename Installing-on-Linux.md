Install dependencies using your package manager of choice, for example in Ubuntu:

    sudo apt-get install mplayer imagemagick libmagickwand-dev

You also need ruby and ruby-dev

    sudo apt-get install make ruby ruby-dev

And for ffmpeg on Linux Mint 17:

    sudo add-apt-repository  ppa:mc3man/trusty-media
    apt-get update
    apt-get install ffmpeg

for Ubuntu 15.10:
    
    sudo apt-get install ruby-http-parser.rb ruby-bcrypt ruby-oj

On Fedora, enable the rpmfusion repository (for mplayer) and run:

    sudo yum install ImageMagick ImageMagick-devel mplayer

Then install the lolcommits gem:

    sudo gem install lolcommits

Then you can `lolcommits --enable` in any git repo as above.