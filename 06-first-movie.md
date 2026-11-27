# 6. Your first movie

The movie in the video is **Tears of Steel**, a sci-fi short the Blender Foundation released under **Creative Commons Attribution 3.0**: anyone can download and share it, giving credit. Use it, your own videos, or movies you own.

> Plex also includes free movies with ads. They belong to the studios: you can watch them, but if they appear in a YouTube video, Content ID can claim it. That's why they aren't in the video.

## Download it to the server

Since July 2026 the 1080p file is zipped (about 584 MB); the 720p one (`tears_of_steel_720p.mov`) is not. Files: [download.blender.org/demo/movies/ToS](https://download.blender.org/demo/movies/ToS/).

```bash
sudo mkdir -p "/media/movies/Tears of Steel (2012)"
cd /tmp && wget https://download.blender.org/demo/movies/ToS/tears_of_steel_1080p.mov.zip
sudo apt install -y unzip
unzip tears_of_steel_1080p.mov.zip
sudo mv tears_of_steel_1080p.mov "/media/movies/Tears of Steel (2012)/Tears of Steel (2012).mov"
rm tears_of_steel_1080p.mov.zip
```

## The trick is the name

```
/media/movies/
└── Tears of Steel (2012)/
    └── Tears of Steel (2012).mov
```

**Title (Year)**, each movie in its own folder. That way Plex knows which movie it is and downloads its poster.

**Permissions:** the `plex` user only needs to read. Folders `755` and files `644` (what you get above) are enough. If you copy files another way, check with `ls -l`.

## Create the library

*Plex → + → Add Library → Movies → Add folders → `/media/movies` → Add Library.* After the scan, the movie shows up with its poster.

## Credit

If you show it, credit it:

```
Tears of Steel — (CC) Blender Foundation | mango.blender.org — CC BY 3.0
Music: (C) Joram Letwory - www.tearsofsteel.org — CC BY-ND 3.0
```
