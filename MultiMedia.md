# 📍️ Commands

## ✅️ ffmpeg

* `-ss 10`: از ثانیهٔ ۱۰ شروع کن
* `-t 30`: سی ثانیه بردار.
* `-c copy`: بدون رمزگذاری مجدد یعنی فقط کپی جریان صدا.
* `-i input.ext` : فایل ورودی

```shell
ffmpeg -ss <Second> -i input.mp3 output.mp3 # از ثانبه مشخص شده تا انتها را در خروجی قرار بده 
ffmpeg -ss <Second> -i input.mp3 -t 30 -c copy output.mp3 # از ثانبه مشخص شده شروع کن و ۳۰ ثانبه بردار و بقیه رو حذف کن 
ffmpeg -i input.mkv -c copy output.mp4 # تبدیل «ام‌کاوی» به «ام‌پی‌فور» توس دستور شل
for f in *.mkv; do ffmpeg -i "$f" -c copy "${f%.mkv}.mp4"; done
```
