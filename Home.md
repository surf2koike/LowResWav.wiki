# LowResWav
Welcome to the LowResWav wiki!

## What is LowResWav?
- This software creates linear PCM .wav files with lower resolution (bit-depth) from a source .wav file by cutting less significant bits.
- These files can be used for checking the quality of user's audio system and user's hearing ability.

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

- Notes

This software supports only linear PCM .wav files (16bit or 24bit) with WAVEFORMATEX structure.

