## Maintenance
[Intent to package: Snaps are universal Linux packages · Issue #704 · MaartenBaert/ssr](https://github.com/MaartenBaert/ssr/issues/704)

## Intent to package: Snaps are universal Linux packages
Dear maintainer(s), 

[Snaps are universal Linux packages](https://snapcraft.io) that can be installed and run on many GNU+Linux distributions with ease.  I've been following the [Snapcrafters](https://forum.snapcraft.io/t/join-snapcrafters/1325) instructions and [have built a working snap on the Snap Store](https://snapcraft.io/simplescreenrecorder-brlin), you may try it by running the following commands after [installing snapd](https://docs.snapcraft.io/installing-snapd/6735):

    sudo snap install --channel=edge --devmode simplescreenrecorder-brlin
    sudo snap install core
    sudo snap connect simplescreenrecorder-brlin:alsa

Currently, the only feature that is not working is the OpenGL recording, which is technically not seemed to be possible due to the confined and dependency-separated nature of snap apps. In addition to make it build under non i386/AMD64 architectures, this feature is currently disabled in the snap.

I'm also looking forward to working with you to make the packaging work upstream (if you're interested).  You may want to check out the current [packaging recipe](https://github.com/Lin-Buo-Ren/simplescreenrecorder-snap/blob/master/snap/snapcraft.yaml), the [documentation](https://docs.snapcraft.io), registering a developer account on the [Snap Store](https://snapcraft.io/store), and [get in touch with us](https://forum.snapcraft.io) to transfer the work under your control.

Thanks for your time and attention.