Hey, thanks for using this easy script, i made this script so you dont have to manually download your whole playlist track by track, thanks to yt-dlp it is easy so i automated it

first of all, download the latest version of python:

---------------------------------

https://www.python.org/downloads/

---------------------------------

Make sure during the installation you check "add python to path", and also check "run installation with admin rights", just so nothing breaks

once that is done, open your cmd and paste in the following:

-----------------------------

python -m pip install yt-dlp

-----------------------------

then install ffmpeg

-----------------------------

https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip

-----------------------------

create a folder in C:\ (eg: C:\ffmpeg\

------------------------------

extract the downloaded zip here and unzip it

------------------------------

press the windows button and type in "enviroment variables" and click the first option

------------------------------

under either user (the top option) or system (the bottom option) click on the path option, click edit, click new, and name it C:\ffmpeg\bin then click OK

------------------------------

close the window and open cmd, type in ffmpeg -version , if it responds, you did it


After this is done, run the setup.bat script in the music downloader folder, and after it finished youre ready to use the downloader!


Open the downloader script, choose your preferred options, and finally paste in the link of the video you want downloaded!


yt-dlp saves the videos in (C:\Users\User), then the script moves every mp4 file to the selected directory, this is kind of janky but the script breaks otherwise, so make sure you dont have mp4 files in this location!

The idea for this script was mine and the code was written with the help of chatgpt!