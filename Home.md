# LowResWav
Welcome to the LowResWav wiki!

![](https://github.com/surf2koike/LowResWav/wiki/img/How_LowResWav_works.png)

## What is LowResWav?
- This software creates linear PCM .wav files with lower resolution (bit-depth) from a source .wav file.
- It's internal logic for signal processing is just to cut information of less significant bits. Any techniques to preserve original sound quality such as dithering or noise shaping aren't used. 

## How to install
- put lowreswav.py file onto your computer which can run python3
- install wavio module

`$ pip install wavio`

## How to use
- Usage

`$ python3 lowreswav.py music24bit.wav`

- Results

Lower resolution .wav files (from original resolution to 8) are created in the same directory where the source file is located.
```
$ python3 lowreswav.py music24bit.wav
music24bit_24.wav (24bit)
music24bit_23.wav (23bit)
:
music24bit_09.wav (9bit)
music24bit_08.wav (8bit)
```
## A sample use case for audiophiles
1. create a 60 sec .wav file from your favorite music in a flac format using [SoX(Sound eXchange)](https://sourceforge.net/projects/sox/)   

`$ sox original_music.flac audition_track.wav fade t 0 60 5`

2. create lower resolution .wav files by this software

`$ python3 lowreswav.py audition_track.wav`

3. put created .wav files onto a hard drive where your music player can access.

4. listen to them and find a resolution which you cannot distinguish from an original resolution.
The resolution should correspond to the quality of your audio system and hearing ability.

## Notes

This software supports only linear PCM .wav files (16bit or 24bit) with WAVEFORMATEX structure.

