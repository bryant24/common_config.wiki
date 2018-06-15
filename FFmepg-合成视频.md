```
ffmpeg -threads 2 -y -r 25 -vcodec libx264 -t 10 -i /tmpdir/image%04d.jpg -b 5000k  output.mp4


参数的解释含义：

-threads 2 以两个线程进行运行， 加快处理的速度。

-y 对输出文件进行覆盖

-r 25 fps设置为10帧/秒（不同位置有不同含义，后面再解释）

-i /tmpdir/image%04d.jpg 输入图片文件，图片文件保存为 image0001.jpg image0002.jpg ….

-i audio.mp3 输入的音频文件

-vcode 编码格式libx264 

-b 指定200k码率 

-absf aac_adtstoasc 将结果的音频格式转为faac格式时需要这个选项。

```