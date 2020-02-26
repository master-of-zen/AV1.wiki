# Aom page 
Aom is reference encoder, it delivers best efficiency while being relatively slowest encoder out.
Relative bitrate save to x265/vp9 is ~30%

[Latest Build](https://ci.appveyor.com/project/marcomsousa/build-aom)

Basic Usage: `aomenc <options> -o output source`

## Encoding modes:

*  Constant quality (Q)
*  Constrained quality (CQ)
*  1/2-pass constant bitrate (CBR)
*  1/2-pass average bitrate (VBR)

### Constant Quality

(Q) mode will ensure  which will ensure that every frame gets as much bits as it need to achieve a certain (perceptual) quality level, rather than encoding each frame to meet a bit rate target (similar to CRF in x264/x265 but acts little differently). This mode is good if you not constrained to certain size and look to achieve best quality for encoding, archiving, re-encoding. 

Usage: ` --end-usage=q --cq-level=Value`   
Value: 0-63 bigger number = worse quality = smaller size, also slightly faster encoding   
Optimal values: 30-35 for 720p+ content. Values ~40 is suitable for 'dirty encodes'

### Constrained Quality
CQ constrained quality mode that will try to achieve set quality level without going over set bitrate constrain.  
The quality is set by `--cq-level=` value. Bitrate limit set by `--target-bitrate=`.
This mode useful for general encoding of series of videos. 

Usage: ` --end-usage=cq --cq-level=Value --target-bitrate=Bitrate `  
Value: 0-63 bigger number = worse quality = smaller size.  
Bitrate: Set in Kb. For 1400Kb/s: `1400`

## Two-Pass
Two-Pass encoding needed to ensure that encoded video is withing certain target bitrate, two-pass is must-do for CBR/VBR modes.  
First pass is fast pass that will create log file that will be used on second pass. No actual video encoded.  
Second pass will encode video using created log file.  
For setting passes use the `--pass=1` and `--pass=2` options, respectively.  
For pass 1, output to a null file descriptor, not an actual file. (`/dev/null` for linux, and `^ NUL`)   
On pass 1: `--passes=2 --pass=1 --fpf=file`  
On pass 2: `--passes=2 --pass=2 --fpf=file`   

### Variable Bitrate (VBR)
In this mode encoder will try achieve target bitrate for encoding while varying .  
This mode focuses on being most efficient at given encoding bitrate, favorable mode for general usage.  
Usage: `--end-usage=vbr --target-bitrate=Bitrate`   
Bitrate: Set in Kb. For 1400Kb/s: `1400`

### Constant Bitrate (CBR)
In this mode, it will simply try to reach the specified bit rate on average.  
This mode focuses on speed and file size. It's not optimal mode for quality encoding  
Usage: `--end-usage=cbr --target-bitrate=Bitrate`  
Bitrate: Set in Kb. For 1400Kb/s: `1400`

## Speed, Quality, and Compression Efficiency
Option `-cpu-used=` sets how efficient/fast the compression will be.  
For `-good`(default mode) range 0-5, for `-rt` (realtime) mode range is 6-8.
Most optimal speed/quality value is 4.  
Time required for modes 5 to 0 correlates as:  
5:1x, 4:2x, 3:2.5x, 2:6.5x, 1:10.4x, 0:24.7x

