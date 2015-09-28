feel free to use the [github issue tracker](https://github.com/bill-auger/av-caster/issues) for questions or comments

###NEWS:

gStreamer seems to be working out quite well so far - it is currently capturing screen and camera and displaying them in preview windows - one nice feature was discovered that gStreamer handles screen resolution/orientation changes gracefully - even if the width/height parameters specified are or become out of range gStreamer deaults to full screen where the ffmpeg implementation would crash in this situation - the folks on the IRC were fairly confident that gStreamer was capable of fullfilling all of this project's media requirements so it was probably a good decision to switch

####2015-09-23

this project's initial prototype was implemented as a GUI frontend to a ffmpeg/avconv command-line but this approach had some critial limitations and the gStreamer native API was introduced to supply the missing features - we are now exploring the fitness of gStreamer for the handling of all media functionality without the ffmpeg dependency
