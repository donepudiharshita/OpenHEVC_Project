# OpenHEVC Encoder and Decoder Functionalities

## Project Overview

This project demonstrates the basic functionalities of an HEVC (High Efficiency Video Coding) encoder and decoder using the OpenHEVC framework on Ubuntu Linux.

The application allows users to:

- Encode an MP4 video into HEVC (.hevc) format
- Decode an HEVC video back into MP4 format
- Display video information
- Calculate compression ratio
- Display performance statistics

---

## Features

- Video Encoding (H.264 → HEVC)
- Video Decoding (HEVC → MP4)
- Compression Ratio Calculation
- Performance Statistics
- Video Information Display
- Command Line Menu Interface

---

## Project Structure

```
OpenHEVC_Project/
│
├── src/
│   ├── main.cpp
│   ├── encoder.cpp
│   ├── encoder.h
│   ├── decoder.cpp
│   ├── decoder.h
│   ├── utils.cpp
│   └── utils.h
│
├── input/
│   └── sample.mp4
│
├── output/
│   ├── output.hevc
│   └── decoded.mp4
│
├── openHEVC/
│
├── README.md
└── CMakeLists.txt
```

---

## Software Requirements

- Ubuntu 24.04
- GCC / G++
- FFmpeg
- OpenHEVC
- Git

---

## Compilation

Compile the project using:

```bash
g++ src/main.cpp src/encoder.cpp src/decoder.cpp src/utils.cpp -o openhevc_project
```

---

## Run

Execute:

```bash
./openhevc_project
```

---

## Menu

```
===== OpenHEVC Encoder & Decoder =====

1. Encode Video
2. Decode Video
3. Show Video Information
4. Show Compression Ratio
5. Show Performance Statistics
6. Exit
```

---

## Encoding

The project converts:

```
sample.mp4
```

to

```
output.hevc
```

using:

```
FFmpeg + HEVC (libx265)
```

---

## Decoding

The encoded HEVC stream is decoded back into:

```
decoded.mp4
```

---

## Performance Statistics

The project displays:

- Original File Size
- Encoded File Size
- Decoded File Size
- Compression Ratio
- Encoding Status
- Decoding Status

---

## Sample Result

```
Original Size : 3058 KB

Encoded Size : 719 KB

Decoded Size : 1416 KB

Compression Ratio : 4.25 : 1

Encoding : Successful

Decoding : Successful
```

---

## Technologies Used

- C++
- OpenHEVC
- FFmpeg
- Git
- Ubuntu Linux

---

## Author

Harshita Donepudi

SRM University AP

B.Tech Computer Science and Engineering
