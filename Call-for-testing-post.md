## Maintenance
* [The Snapcraft Forum](https://forum.snapcraft.io/t/call-for-testing-simplescreenrecorder-0-3-11/10482)
* [Reddit r/ubuntu subreddit](https://www.reddit.com/r/Ubuntu/comments/b2z3wn/call_for_testing_the_unofficial/)

## Call for testing: SimpleScreenRecorder 0.3.11
I would like to announce a call of testing for the 0.3.11 version of the unofficial SimpleScreenRecorder snap.  [SimpleScreenRecorder](https://www.maartenbaert.be/simplescreenrecorder/) is a feature-rich screen recorder.

![Screenshot of the application running as a snap](https://cdn.staticaly.com/gh/Lin-Buo-Ren/simplescreenrecorder-snap/1fbbaf49/snap/local/screenshots/welcome-screen.png)

## How to install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/simplescreenrecorder-brlin)

or, in a terminal:

    # Install the snap #
    sudo snap install --channel=beta simplescreenrecorder-brlin
    
    # Connect the snap to optional security confinement interfaces #
    ## To allow access to ALSA devices ##
    sudo snap install core
    sudo snap connect simplescreenrecorder-brlin:alsa
    
    # Launch the application #
    simplescreenrecorder-brlin
    
## What to test
* Can you properly launch the application?
* Can you properly record a video using the application?
* (If you have a non AMD64 device) can you run the application without issue on non-AMD64 architecture devices?
* Do you notice any problems during running the application?

## How to contribute
Here's the source repository of the snap:  
<https://github.com/Lin-Buo-Ren/simplescreenrecorder-snap>

Please report any issues regarding the use of the snap to the snap's issue tracker:  
<https://github.com/Lin-Buo-Ren/simplescreenrecorder-snap/issues>

