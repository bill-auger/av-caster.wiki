DONE:
\#10 - config GUI feature
  * design GUI (mostly done)
\#12 - video preview feature
  * implement JUCE GstreamerVideo class prototype

CURRENT:
\#12 - video preview feature
  * initial gstreamer implementation
  * caotures screen and webcam and outputs to GstreamerVideo preview windows
  * removed unneeded JUCE modules
  * downgraded JUCE to v3.1.1
  * added model class (not connected to GUI)

TODO:
\#10 - config GUI feature
  * add missing controls
  * populate comboboxes
  * subscribe/connect controls to value holders
  * sanity checks
  * test for device/screen existence

// some usefulk links
https://packages.qa.debian.org/g/gstreamermm-1.0.html
http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-gstvideooverlay.html
