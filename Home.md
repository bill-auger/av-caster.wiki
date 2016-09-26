please use the [github issue tracker][tracker] for bug reports and join the [gitter chat][gitter] for other questions or comments.

[![gitter chat][gitter-img]][gitter]


### NEWS:

#### 2016-09-23
* [GitHub user fa7ad][fa7ad] has created an [AUR repo for AvCaster][aur]

#### 2016-09-13
* started packaging for Arch, Fedora 24, OpenSuse Leap 42.2
* currently packaging for the following distros:
  * Arch
  * Debian 9
  * Fedora 23, Fedora 24
  * OpenSuse Leap 42.2, OpenSuse Tumbleweed
  * Ubuntu 16.04

#### 2016-05-16
* added detailed in-app configuration help
* [GitHub user 06needhamt][06needhamt] has done some preliminary work on an android port
* started packaging for Ubuntu 16.04
* stopped packaging for Centos 7, RedHat RHEL7, Suse SLE12, and Ubuntu 15.10
* currently packaging for the following distros:
  * Debian 8/testing
  * Fedora 23
  * OpenSuse Tumbleweed
  * Ubuntu 16.04

#### 2016-03-07
* chat feature is fully implemented and configurable

#### 2016-02-16
* added program icon and desktop launch file

#### 2016-02-11
* made the GUI layout more modular to facilitate new "look-and-feel" designs
* i would also like to welcome designuiru to the project who has offered to help out with some new design

#### 2016-01-24
* the screen and camera capture can now be turned on and off at runtime via control buttons
* tracing is enabled in release build

#### 2015-12-26
* an experimental chat feature is mostly implemented and should be usable for the next version
* i would also like to welcome sonulohani to the project who has offered to help out with some new design

#### 2015-12-02
* package repositories are now hosted on the [OpenSUSE Build Service][obs] for the following distros:
  * CentOS 7
  * Debian 8/testing
  * Fedora 23
  * OpenSuse Tumbleweed
  * RedHat RHEL7
  * Suse SLE12
  * Ubuntu 15.10

#### 2015-11-07
* the stream output and live preview can now be turned on and off at runtime via control buttons

#### 2015-11-02
* implemented saving configurations as separate presets with some default presets for file and rtmp output and one with LCTV hard-coded as destination

[click here for the latest demo](https://www.livecoding.tv/video/lctv-gstreamer-gui-client-352/)

#### 2015-10-27
* allow streaming without a camera

#### 2015-10-21
* milestone 'first usable version' reached - fullscreen screencap, camera overlay, and audio streaming to LCTV with real-time video previews

#### 2015-10-15
* the first full-chain end-to-end broadcast with the new client - fullscreen screencap, camera overlay, and audio streaming to LCTV

* the first end-to-end broadcast with the new client - fullscreen test source, second test source overlay, and audio streaming to LCTV

#### 2015-10-11
* several days of reading , tweaking , and head-scratching in a quagmire have bourne some fruits in the past few days which have marked an encouraging leap forward with the most tenuous and fussy bits implemented - the AvCaster client is now streaming camera and audio into LCTV quite nicely with no apparent stability issues - the only two milestone features remaining are compositing and the splitting of the inputs between the GUI and the muxer

* the first broadcast with the new client with real video - fullscreen camera and audio streaming to LCTV

#### 2015-10-06
* today was the first broadcast with the new client - fullscreen test source and audio streaming to LCTV

#### 2015-09-28
* gStreamer seems to be working out quite well so far - it is currently capturing screen and camera and displaying them in preview windows - one nice feature was discovered that gStreamer handles screen resolution/orientation changes gracefully - even if the width/height parameters specified are or become out of range gStreamer defaults to full screen where the ffmpeg implementation would crash in this situation - the folks on the IRC were fairly confident that gStreamer was capable of fullfilling all of this project's media requirements so it was probably a good decision to switch

#### 2015-09-23
* this project's initial prototype was implemented as a GUI frontend to a ffmpeg/avconv command-line but this approach had some critial limitations and the gStreamer native API was introduced to supply the missing features - we are now exploring the fitness of gStreamer for the handling of all media functionality without the ffmpeg dependency


[tracker]:    https://github.com/bill-auger/av-caster/issues
[gitter-img]: https://badges.gitter.im/Join%20Chat.svg
[gitter]:     https://gitter.im/bill-auger/av-caster
[obs]:        http://software.opensuse.org/download/package?project=home:bill-auger&package=av-caster
[aur]:        https://aur.archlinux.org/packages/av-caster/
[fa7ad]:      https://github.com/fa7ad/av-caster-aur/
[06needhamt]: https://github.com/bill-auger/av-caster/issues/53
