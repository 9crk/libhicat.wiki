##The way To Use OpenCV do black-line tracking.

1.check out the files.
zhouhua@vbox:~/work/test/hicat/libhicat/app$ ls
build.sh  capture.cpp  hi.html  match      model2.jpg  myImage.jpg
capture   env.sh       hi.jpg   match.cpp  model.jpg

2.copy capture.cpp as a demo
cp capture.cpp lineTrack.cpp

3.modify build.sh, add  content below
arm-hisiv100nptl-linux-g++ lineTrack.cpp ../lib/libhisiv.a -I../include -lpthread -lm -o lineTrack -I$CV_LIBPATH/include/opencv -I$CV_LIBPATH/include -L$CV_LIBPATH/lib/ -lopencv_highgui -lopencv_imgproc -lopencv_core 

4.