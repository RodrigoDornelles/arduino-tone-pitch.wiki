### Include Examples ###
#### precise tune ####
```C
#include <Arduino.h>
#include <Pitch/Tone440.h>
```
#### third-party library compatible ###
```C
#include <Arduino.h>
#define TONE_USE_INT
#include <Pitch/Tone440.h>
```
#### config header with precise tune ####
```C
#include <Arduino.h>
#define TONE_PITCH 440
#include <Pitch.h>
```
#### config header with third-party library compatible ####
```C
#include <Arduino.h>
#define TONE_USE_INT
#define TONE_PITCH 440
#include <Pitch.h>
```
#### arduino default tune ####
```C
#include <Arduino.h>
#include <Pitch/ToneDefault.h>
```
#### config header with arduino default tune ####
```C
#include <Arduino.h>
#define TONE_PITCH_DEFAULT
#include <Pitch.h>
```