# LowResWav
Welcome to the LowResWav wiki!

## What this software provides
- This software creates linear PCM .wav files with lower resolution from a source .wav file by cutting less significant bits.
- These files can be used for checking the quality of user's audio system and user's hearing ability.

## How to install
- put lowreswav.py file onto your computer which can run python3
- install wavio module

`$ pip install wavio`

## How to use
- usage

`$ python3 lowreswav.py musicfile.wav`

- results

Lower resolution .wav files (from original resolution to 8) are created in the same directory where the source file is located.
```
$ python3 lowreswav.py musicfile.wav
musicfile_24.wav (24bit-equivalent resolution)
musicfile_23.wav (23bit-equivalent resolution)
:
musicfile_09.wav (9bit-equivalent resolution)
musicfile_08.wav (8bit-equivalent resolution)
```

- caution

This software supports only linear PCM .wav files (16bit or 24bit) with WAVEFORMATEX structure.

