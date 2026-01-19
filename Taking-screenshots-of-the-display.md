# ONLY for experimental/test builds
On experimental/test builds you can use the following script to get back an upscaled "screenshot" from the radio.

## Option A - App

[https://github.com/jcalado/radshot](https://github.com/jcalado/radshot)

## Option B - Code

## Requirements
- pyserial
- pillow

## get-screenshot.py
```python
#!/usr/bin/env python3
from binascii import hexlify
from struct import pack
from serial import Serial
from sys import argv, exit
from PIL import Image
import os

if len(argv) != 2:
    print('Usage: %s <serial port>' % argv[0])
    exit(1)

# --- grab raw 128×64 bitscreen dump ---
s = Serial(argv[1], baudrate=115200, timeout=0.10)
s.write(bytearray([0x41, 0x41]))
total = 0
bitmap = b''
while total < 1024:
    bitmap += s.read(1024 - total)
    total = len(bitmap)

def get_pixel(b, x, y):
    return (b[x + ((y // 8) * 128)] >> ((y & 7))) & 1

def set_pixel(b, x, y, c):
    b[(x // 8) + ((63 - y) * 16)] |= (c << (7 - (x & 7)))

out = bytearray(1024)
for y in range(64):
    for x in range(128):
        set_pixel(out, x, y, get_pixel(bitmap, x, y))

# --- write 1-bit BMP ---
size = (2*4) + 1024 + 14 + 40
header = pack('<2sLHHL', b'BM', size, 0, 0, 54 + (2*4))
info = pack('<IIIHHIIIIII', 40, 128, 64, 1, 1, 0, 1024, 2835, 2835, 2, 0)
lut = pack('<II', 0xE0F6FF, 0)
with open('screenshot.bmp', 'wb') as f:
    f.write(header + info + lut + out)

# --- upscale by 4× with nearest-neighbor ---
img = Image.open('screenshot.bmp')
up = img.resize((128*4, 64*4), resample=Image.NEAREST)
up.save('screenshot.png')
os.remove('screenshot.bmp')

print("Saved screenshot.png")
```

## Examples
![screenshot](https://github.com/user-attachments/assets/28e4ae43-6a88-4f05-bc13-cbbd2560aea2)
![screenshot](https://github.com/user-attachments/assets/3df2168b-4358-4f5b-a266-a25133b6f5d4)

