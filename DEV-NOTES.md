###CURRENT:

###TODO:
  * verify the runtime dependencies
  * connect remaining config GUI controls
  * fix broken release build then change
    make CONFIG=Debug && mkdir -p $BIN_DIR && mv build/av-caster-dbg $BIN_DIR/ &&
    to
    make CONFIG=Release && mkdir -p $BIN_DIR && mv build/$PROJECT_NAME $BIN_DIR/ &&
  * sanity checks/validations  
  * test for device/screen existence  
  * add TaceAvCaster.h to jucer (after upgrade)
  * rename bitrateCombo to videoBitrateCombo (after upgrade)
  * $(if $(filter-out x86_64 , $(shell uname -m)) , -malign-double , -fPIC) (after upgrade)
  * detect camera resolutions
  * detach cameraDevices and audioDevices from main configStore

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
```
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

arch additional reqs  
libgstopencv.so  
libgstopenal.so
```

####detect camera resolutions
```
$ v4l2-ctl -d /dev/video0 --list-formats-ext
ioctl: VIDIOC_ENUM_FMT
        Index       : 0
        Type        : Video Capture
        Pixel Format: 'YUYV'
        Name        : YUYV 4:2:2
                Size: Discrete 640x480
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 160x120
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 176x144
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 320x240
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 352x288
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 1280x720
                        Interval: Discrete 0.100s (10.000 fps)
 
        Index       : 1
        Type        : Video Capture
        Pixel Format: 'MJPG' (compressed)
        Name        : Motion-JPEG
                Size: Discrete 640x480
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 160x120
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 176x144
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 320x240
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 352x288
                        Interval: Discrete 0.033s (30.000 fps)
                Size: Discrete 1280x720
                        Interval: Discrete 0.033s (30.000 fps)
```
or:
```
#include <sys/ioctl.h>
enum v4l2_buf_type type = V4L2_BUF_TYPE_VIDEO_CAPTURE;
struct v4l2_fmtdesc fmt;
struct v4l2_frmsizeenum frmsize;
struct v4l2_frmivalenum frmival;

fmt.index = 0;
fmt.type = type;
while (ioctl(fd, VIDIOC_ENUM_FMT, &fmt) >= 0)
{
  frmsize.pixel_format = fmt.pixelformat;
  frmsize.index = 0;
  while (ioctl(fd , VIDIOC_ENUM_FRAMESIZES, &frmsize) >= 0)
  {
    if (frmsize.type == V4L2_FRMSIZE_TYPE_DISCRETE)
      printf("%dx%d\n" , frmsize.discrete.width , frmsize.discrete.height) ;
    else if (frmsize.type == V4L2_FRMSIZE_TYPE_STEPWISE)
      printf("%dx%d\n" , frmsize.stepwise.max_width , frmsize.stepwise.max_height) ;
    frmsize.index++;
  }
  ++fmt.index ;
}
```
