###DONE:
\#10 - config GUI feature  
  * design GUI (mostly done)  
\#12 - video preview feature  
  * implement JUCE GstreamerVideo class prototype  
  * initial gstreamer implementation  
  * caotures screen and webcam and outputs to GstreamerVideo preview windows  
  * removed unneeded JUCE modules  
  * downgraded JUCE to v3.1.1  
\#11 persistence feature  
  * added model class (not connected to GUI)  
  * created default XML config  
  * load config from JUCE binary storage or default XML  
  * store config to JUCE binary storage  
  * populate config comboboxes  
  * fully generalized GstreamerVideo class  
  * connected GUI to config value holders  
  * connect config value holders to GUI  
  * add missing model members  
\#10 - config GUI feature  
  * add missing GUI controls  
\#11 persistence feature  
  * added cameraDevices list to storage and populated combobox  
  * added audioDevices list to storage and populated combobox (device detection nyi)  
\#10 - config GUI feature  
  * add start/stop buttons
\#12 - video preview feature  
  * refactored model and controller classes  
  * moved GstreamerVideo window handle attachment back into GstreamerVideo class
\#16 - audio capture feature  
  * implement audio capture to null sink  
\#15 - text overlay feature  
  * implement text redering from flat file to null sink  
misc
  * factored pipeline configuration into seperate methods per bin
  * preliminary codes for compositing and network output
  * de-parented camera and audio devices from main config tree
\#17 - implement stream muxing feature  
  * implemented stream muxing of test video and audio  
\#13 - implement network stream feature  
  * implemented hard-coded network stream of mux  
misc
  * removed AvCaster::VideoConvert
  * added AvCaster::MixerBin
  * removed AvCaster::ScreencapSource , AvCaster::CameraSource ,
            AvCaster::AudioSource , AvCaster::TextSource
  * factored alerts display out of timer as AvCaster::DisplayAlert()
  * added GST namespace 
  * sanitize stored combobox selections
  * moved Config->node2Array() to AvCasterConfig->nodeValues()
  * added public AvCaster::DevicesNames() for AvCasterConfig->nodeValues()
  * added AvCasterConfig->sanitizeIntProperty() and
          AvCasterConfig->sanitizeComboProperty() helpers
  * added AvCaster:: AvCaster::MakeElement() , AvCaster::MakeCaps() , AvCaster::AddElement()
          AvCaster::LinkElements() , AvCaster::AddGhostPad() helpers
  * renamed OutputSink to MixerSink and moved into MixerBin
  * renamed AvCaster::MixerBin to AvCaster::CompositorBin
  * renamed AvCaster::MixerSink to AvCaster::CompositorSink
  * renamed AvCaster::AddGhostPad() to AvCaster::MakeStaticGhostPad()
  * added AvCaster::MakeRequestGhostPad()

###CURRENT:


###TODO:
\#10 - config GUI feature  
  * sanity checks/validations  
  * test for device/screen existence  
  * add TaceAvCaster.h to jucer (after upgrade)
  * rename bitrateCombo to videoBitrateCombo (after upgrade)

###some usefulk links  
https://packages.qa.debian.org/g/gstreamermm-1.0.html  
http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-gstvideooverlay.html  

NOTES:
  currently locked at 3.1.1 because of scaled resolutions bug


v4l2bufferpool libv4l2 converter detected, disabling CREATE_BUFS