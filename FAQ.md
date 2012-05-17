### I'm getting images that are plain black, with the commit message over them?
Your camera may need more time to warm up.  Try adjusting the `LOLCOMMITS_DELAY` variable to add a time delay in seconds.

### How do I customize which device is used on Linux?
There is not currently an option for this, but it's pretty easy to change the code.  Open `lib/lolcommits.rb` and find the `mplayer` command.  It should look like:

          _, r, _ = Open3.popen3("mplayer -vo jpeg:outdir=#{tmpdir} -frames #{frames} tv://")

Add the `-tv device=<device>` option.  So, if you wanted it to use `/dev/video1`, you would make it look something like:

      _, r, _ = Open3.popen3("mplayer -vo jpeg:outdir=#{tmpdir} -tv device=/dev/video1 -frames #{frames} tv://")
