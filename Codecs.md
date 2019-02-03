# CODEC 101 #

## ADPCM ##
Codecs are roughly defined by:
- layout or frame format (how data is organized, frame size, how channels are interleaved, etc)
- decoding function (how 4-bit becomes 16-bit)
- headers to seek/reset state, or none

Decoding roughly transforms a 4-bit ADPCM code (nibble) to some value, that depends on previous 16-bit history samples to become the final 16-bit sample.

Most codecs are mono with a few having stereo (or more) modes, rest just interleave channel data at configurable sizes.

### IMA ###
Defined by Intel/DVI and recommended by the IMA (Interactive Multimedia Association).

Main decoding depends on: 
- step_table and step_index_table config
- nibble expand with a series of ops, then modifying previous sample


Main codecs
- IMA: base raw codec, no frames
  - DVI IMA: same with different nibble order
  - 3DS, SNDS, OTNS, WV6, ALP, FFTA2, etc: change main decoding slightly
  - UBI IMA: custom file header and decoding
- MS-IMA: headered frames, odd samples per frame
  - Reflections IMA: custom data layout
  - NDS IMA: even samples per frame
  - RAD IMA, DAT4 IMA
  - Apple/Quicktime IMA: smaller header
  - XBOX-IMA: fixed-size frames, even samples per frame
    - FSB-IMA: different header format
    - Wwise IMA: machine endian
  - AWC IMA
  - H4M IMA: variable frame formats controlled by blocks
- OKI (aka Dialogic ADPCM/VOX): smaller step table, 12-bit output
  - PC-FX: 
  - 'OKI 16': 16-bit output
- YAMAHA (aka AICA): custom tables
  - 'framed' YAMAHA
  - NXAP: unknown variation


### BRR/XA ###
Defined by Sony's researchers (mid ~1980s?), unsure of actual name. BRR = Bit Rate Reduction.

Main decoding depends on: 
- coefs/filter and shift/scale config
- scaled nibble, adjusted with hist1 sample * coef1 + hist2 sample * coef2

Codecs
- BRR / SNES ADPCM: simple layout, 4-coef table, shifts
- XA (PS1/CD-i): complex layout (for CD features)
- ADP/DTK: simple layout, int hist clamping
- PS-ADPCM (aka VAG): simple layout, 5-coef table, SPU flags
  - PS-ADPCM with bad flags: crafty devs reuse flags for other causes
  - PS-ADPCM with configurable frame size, no flags
- AFC/XMD/ASF/LSF/L5-555/PROCYON: quirky but close to XA
- FADPCM: complex layout
- EA-XA: slightly modified decoding
  - MAXIS XA: modified layout
  - EA-XA v2: has PCM blocks
    - EA-XAS v0: has header frames
      - EA-XAS v1: complex layout
- ADX: scales, 2-coef table per file
- GC-ADPCM (aka DSP): scales, 16-coef table per file
  - DSP with subinterleave
- MSADPCM: configurable frames, scales, complex fixed table (theoretically configurable)
  - Cricket Audio MSADPCM: minor variation

## OTHERS ##
Custom or unique enough.

- MTA: YAMAHA-like with multi tables
- MTA2: EA-XAS v1-like with shift tables
- HEVAG: PS-ADPCM-like with multi tables and 4 hist samples
- MC3: 3-bit ADPCM
- Westwood: VBR, multi-mode
- ACM: multi-mode, unknown
- ESS: Eugen Systems multi-pass ADPCM
- 8-bit XA
