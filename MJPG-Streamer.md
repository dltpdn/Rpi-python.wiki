* 의존 패키지 설치
   * `sudo apt-get update`
   * `sudo apt-get install libjpeg8-dev imagemagick libv4l-dev`

* 소스코드 다운로드
  * `wget http://sourceforge.net/code-snapshots/svn/m/mj/mjpg-streamer/code/mjpg-streamer-code-182.zip`
  * `unzip mjpg-streamer-code-182.zip`
  * `cd mjpg-streamer-code-182/ mjpg-streamer`

* 패치적용
  * `wget https://github.com/swkim01/RaspberryPiWithIOT/raw/master/ch7/input_uvc_patch`
  * `patch -p0 < input_uvc_patch`

* 빌드
  * `make USE_LIBV4L2=true clean all`
  * `sudo make DESTDIR=/usr install`

* 실행
  * `mjpg_streamer -i "input_uvc.so -d /dev/video0  -n -f 30 -r 1280x720" -o "output_http.so -n -w /usr/www"`
