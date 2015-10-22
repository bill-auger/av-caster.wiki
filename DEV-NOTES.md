###CURRENT:


###TODO:
\#10 - config GUI feature  
  * sanity checks/validations  
  * test for device/screen existence  
  * add TaceAvCaster.h to jucer (after upgrade)
  * rename bitrateCombo to videoBitrateCombo (after upgrade)
  * $(if $(filter-out x86_64 , $(shell uname -m)) , -malign-double , -fPIC) (after upgrade)

###some usefulk links  
https://packages.qa.debian.org/g/gstreamermm-1.0.html  
http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-gstvideooverlay.html  

###WARNINGS:
v4l2bufferpool libv4l2 converter detected, disabling CREATE_BUFS

###NOTES:
currently locked at 3.1.1 because of scaled resolutions bug

screen+camera+audio->comp+tees->fake fake->enc->mux->output
gstreamer HEAD behaviour
#  define CONFIGURE_SCREENCAP_CHAIN     1
#  define CONFIGURE_CAMERA_CHAIN        1
#  define CONFIGURE_AUDIO_CHAIN         1
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   1
#  define CONFIGURE_MUX_CHAIN           1
#  define CONFIGURE_OUTPUT_CHAIN        1
#  define CONFIGURE_TEES                0|1
#  define FAUX_SCREEN_SRC               0
#  define FAUX_CAMERA_SRC               0
#  define FAUX_AUDIO_SRC                0
#  define FAKE_MUX_ENCODER_SRC_AND_SINK 1

screen+camera+audio->comp->enc->mux->output
master HEAD behaviour
#  define CONFIGURE_SCREENCAP_CHAIN     1
#  define CONFIGURE_CAMERA_CHAIN        1
#  define CONFIGURE_AUDIO_CHAIN         1
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   1
#  define CONFIGURE_MUX_CHAIN           1
#  define CONFIGURE_OUTPUT_CHAIN        1
#  define CONFIGURE_TEES                0
#  define FAUX_SCREEN_SRC               0
#  define FAUX_CAMERA_SRC               0
#  define FAUX_AUDIO_SRC                0
#  define FAKE_MUX_ENCODER_SRC_AND_SINK 0

screen+camera+comp+tees
#  define CONFIGURE_SCREENCAP_CHAIN     1
#  define CONFIGURE_CAMERA_CHAIN        1
#  define CONFIGURE_AUDIO_CHAIN         0
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   1
#  define CONFIGURE_MUX_CHAIN           n/a
#  define CONFIGURE_OUTPUT_CHAIN        n/a
#  define CONFIGURE_TEES                0|1
#  define FAUX_SCREEN_SRC               0
#  define FAUX_CAMERA_SRC               0
#  define FAUX_AUDIO_SRC                0
#  define FAKE_MUX_ENCODER_SRC_AND_SINK n/a

screen+audio->enc->mux->output
#  define CONFIGURE_SCREENCAP_CHAIN     1
#  define CONFIGURE_CAMERA_CHAIN        0
#  define CONFIGURE_AUDIO_CHAIN         1
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   n/a
#  define CONFIGURE_MUX_CHAIN           1
#  define CONFIGURE_OUTPUT_CHAIN        1
#  define CONFIGURE_TEES                n/a
#  define FAUX_SCREEN_SRC               0
#  define FAUX_CAMERA_SRC               0
#  define FAUX_AUDIO_SRC                0
#  define FAKE_MUX_ENCODER_SRC_AND_SINK 0|1

camera+audio->enc->mux->output
#  define CONFIGURE_SCREENCAP_CHAIN     0
#  define CONFIGURE_CAMERA_CHAIN        1
#  define CONFIGURE_AUDIO_CHAIN         1
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   n/a
#  define CONFIGURE_MUX_CHAIN           1
#  define CONFIGURE_OUTPUT_CHAIN        1
#  define CONFIGURE_TEES                n/a
#  define FAUX_SCREEN_SRC               0
#  define FAUX_CAMERA_SRC               0
#  define FAUX_AUDIO_SRC                0
#  define FAKE_MUX_ENCODER_SRC_AND_SINK 0|1

fakescreen+fakecamera->comp
#  define CONFIGURE_SCREENCAP_CHAIN     1
#  define CONFIGURE_CAMERA_CHAIN        1
#  define CONFIGURE_AUDIO_CHAIN         0
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   1
#  define CONFIGURE_MUX_CHAIN           n/a
#  define CONFIGURE_OUTPUT_CHAIN        n/a
#  define CONFIGURE_TEES                1
#  define FAUX_SCREEN_SRC               1
#  define FAUX_CAMERA_SRC               1
#  define FAUX_AUDIO_SRC                0
#  define FAKE_MUX_ENCODER_SRC_AND_SINK 0|1

fakescreen+fakecamera+fakeaudio->comp->tees->fake fake->enc->mux->output
#  define CONFIGURE_SCREENCAP_CHAIN     1
#  define CONFIGURE_CAMERA_CHAIN        1
#  define CONFIGURE_AUDIO_CHAIN         1
#  define CONFIGURE_TEXT_CHAIN          0
#  define CONFIGURE_COMPOSITING_CHAIN   1
#  define CONFIGURE_MUX_CHAIN           1
#  define CONFIGURE_OUTPUT_CHAIN        0|1
#  define CONFIGURE_TEES                1
#  define FAUX_SCREEN_SRC               1
#  define FAUX_CAMERA_SRC               1
#  define FAUX_AUDIO_SRC                1
#  define FAKE_MUX_ENCODER_SRC_AND_SINK 1


### arch package names
freeglut3-dev           =       freeglut
g++                                                    
libasound2-dev          =       alsa-lib                        1.0.29-1
libcurl4-openssl-dev    =       curl                            7.45.0-1
libfreetype6-dev        =       freetype2                       2.6.1-1
libjack-jackd2-dev
libx11-dev              =       libx11                          1.6.3-1
libxcomposite-dev       =       libxcomposite                   0.4.4-2
libxcursor-dev          =       libxcursor                      1.1.14-2
libxinerama-dev                 libxinerama                     1.1.3-2
libxrandr-dev           =       libxrandr / libxrandr-git       1.5.0-1
mesa-common-dev         =       mesa                            11.0.3-1

