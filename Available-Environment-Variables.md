lolcommits has some options for additional lulz. You can enable these via environment variables like so;                                            
                                                                                                                                                    
* `LOLCOMMITS_DEVICE` set a webcam device - **mac and linux only**                                                                                  
* `LOLCOMMITS_ANIMATE` (in seconds) set time for capturing an animated gif - **mac only & requires ffmpeg**                                         
* `LOLCOMMITS_DELAY` (in seconds) set delay persistently (for slow webcams to warmup)                                                               
* `LOLCOMMITS_FONT` set font file location for lolcommit text                                                                                       
* `LOLCOMMITS_FORK` fork lolcommit runner (capture command forks to a new process, speedily returning you to your terminal)                         
* `LOLCOMMITS_STEALTH` disable notification messages at commit time                                                                                 
                                                                                                                                                    
Or they can be enabled via the following command line arguments in the capture command (located in your repositories `.git/hooks/post-commit` file).
                                                                                                                                                    
* `--device=DEVICE`                                                                                                                                 
* `--animate=SECONDS`                                                                                                                               
* `--delay=SECONDS`                                                                                                                                 
* `--font=FONT_PATH`                                                                                                                                
* `--fork`                                                                                                                                          
* `--stealth`                                                                                                                                       