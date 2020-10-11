# KNOWN BUGS / DEFECTS / OTHERS #

**general**
- some formats loop_end may be 1 sample off, depending if loop end means "loop after playing this sample" or "loop when reaching this sample" 
  - ex. some files suspiciously use "loop_end=123455, num_samples=123456")
- ADPCM variants (ex. DSP, IMA, PS-ADPCM) may need to preserve history when looping (hard to test)
- coding_utils: ffmpeg_make_riff don't always create proper RIFF headers (ok for now but may break if FFmpeg changes stuff)
- dual extensions (ex. ".akb.bytes", ".cdk.wav") not supported
- encoder delay to be researched/fixed:
  * XMA: most formats should be fine work but there may be bugs
  * ATRAC3: GSB+GSP, RXWS, tri-Ace AAC, VAWX, XWB
  * MPEG: SCD, XVAG, MSF (probably not used)
  * ATRAC9: various
- average bitrate is borked for some metas with subsongs
  - segments + layers have incorrect bitrate (EAXMA loop)
- code: performance could be improved, generally unsafe/brittle (little incentive to test/fix)
- code: warning with disabled external libs could be improved (but would result in uglier code)
- plugins: seek code could be faster (very complex to fix)
- Gamecube games (unlike Wii) sample rate should be slightly higher due to a hardware bug
  * https://dolphin-emu.org/blog/2017/11/03/dolphin-progress-report-october-2017/
  * https://github.com/dolphin-emu/dolphin/pull/6040
  * can be hard to impossible to detect when it's Wii or GC
  * not all games are coded expecting this (ex. Killer7 doesn't, some Sonic games do)
  * h4m videos have sample rate 0xBBAA/48042, acknowledging this
  * override with TXTP
- FSB Vorbis/etc: looping uses discard seeking, slow
  * noticeable on slow system when loop start is well into the file, ex. The 25th Ward's SLV_11
  *  > use vorbis_packet_blocksize to get samples to skip
   https://kaworu.ch/blog/2013/09/29/writting-ogg-slash-vorbis-comment-in-c/
- extensionless files don't work inside folders with extension in foobar ("folder.etc/file", "folder.etc\\file")
- mpg123 forces endianess in 8-bit buffer, problematic with endianness?
- winamp: organization, unicode, etc
  - https://github.com/winamp-libre/winamp-libre-archive
  - https://github.com/maxim-zhao/in_vgm
  - https://hydrogenaud.io/index.php/topic,46824.0.html

**components**
- builds: version.mk/version.h could be simplified
- make: ZIP target should include licenses (problematic Win support)
- xmplay: GCC linking can be improved (GCC complaints)
  * check openmpt
- xmplay: no config dialog
- xmplay: extension list bigger than ~1000 crashes the options panel (~v3.8.2.17)
- xmplay: can't use subsongs
  * xmplay seems to expect that vgmstream knows total playtime, and that channels/sample rate doesn't change, which isn't realistic for vgmstream's subsongs
  * see xmp-gme for a possible example
  * accepts ":// (file).txtp" if flag XMPIN_FLAG_OWNFILE is set
- winamp: unicode build problems with UNICODE Windows flag (MSVC default)
- audacious: some compiler warnings could be improved
- audacious: missing C flags? "-O3 -ffast-math" etc
- audacious: subsongs, min version, tags
- audacious allow fake txtp
- test.exe: files with unicode names don't work in Windows CMD (messy to fix and preserve multiplatform code)
  - wmain/WinMain: get wchar args, convert to utf8 (MultiByteToWideChar), pass to normal main
  - internally use utf8
  - when opening new files (WSTREAMFILE?), convert and use _wfopen
  - printf convert to widechar before print too?
  - https://github.com/thpatch/win32_utf8
- test.exe: name is dumb and error-prone

***

**meta**
- XWB XMA: XACT v35/36/37/39 not tested
- XWB MSADPCM: XACT2 looping not tested
- OGL Vorbis: num_samples in non-looping files is a bit off (approx calcs)
- FSB5 PCM24/PCM32: not implemented (no known games)
- FSB4, VAG, Wwise, XWB: sfx or some tracks may loop when they shouldn't due to how loop detection works
- Some Wwise XMA files have loop points even for jingles
- MSF MPEG: strange-sounding bgm_001.msf found in Caladrius Blaze
  * happens also on PS4 AT9, may be encoded like that?
- EA EAAudioCore formats (SNR+SNS, SPS, SNU)
  * some EALayer3 discard modes are not 100% correct ATM (hard to test)
  * missing EASpeex (libspeex variant, for voices)
    * there is a converter out there using EA's DLLs
- Fahrenheit IMA partitio: https://github.com/rutsky/fahrenheit_music_extraction
- MUSC: clicks every new block? decoding problems? [Legend of Spyro: Eternal Night (PS2)?]
- RD03: wrong last shortblock
- WAVE in Cursed Castilla 3DS (.wave): simple CWAV container
- VXN: segments could be played in the same stream instead of subsongs (formats needs to be figured out)
- FF11: movies using PSX_configurable, unknown layout (TXTH/GENH)
- FSHB/.fsb: XBOX-IMA music? [Wallace & Gromit In Project Zoo (XBOX/PC)]
- KDJW/.kma: ?-IMA ADPCM music [Onigiri Online (PC)]
- various sound bank (sfx only), can be supported but complex to figure out and not very useful:
  - 2PSF/.iap: PSX [GANTZ (PS2)]
  - CSL/CSF: DSP [Baten Kaitos (GC), Fragile (Wii)]
  - .gcb: DSP [Burnout (GC)]
  - kabf/.kab: PCM sounds (SQEX's SEAD) [Final Fantasy XV (PC)]
  - .sfx/.xau/SFX1: PSX/XBOX-IMA [Run Like Hell (XBOX/PS2)]
  - .snd: DSP [Tales of Symphonia (GC)]
  - .wav/lnd: compressed sounds [Ever17 (PC)]
  - .wd/WD: PSX [PlayOnline (PS2), Dirge of Cerberus (PS2)]
  - .sp2/SPP2: PSX [Time Crisis 4 (PS3)]
  - .sp3/SPP3: PSX [Time Crisis Razing Storm (PS3)]
  - .dsp+gsb: DSP [Dr. Muto (GC)]
  - .seq/SEQW: PSX [Star Ocean 3, Valkyrie Profile 2]
  - .vab/pBAV: PSX [?]
  - vpkh/vsph: PSX [Air Force Delta (PS2)]
  - .bnk: PSX [Fight Club (PS2)]
  - BANK1.SE: PSX [Sylpheed (PS2)]
  - State of Emergency .bnk
  - State of Emergency 2 .PSH+PSK+SYM
  - Gran Turismo PS2 games: ENGN
  - (existing?): .msc = .msh+msb
  - Seven: XABb (.xb+xh)
  - Sony PS2 XVAB (.xv), XSEH (.voi, .v, .se) [Sony framework SFXs, like RXWS]
  - Stormfront games .bnk
  - Monster 4x4 World Circuit GSB/GWB/GWD files
  - Nintendo .aw/bx (Pikmin, Luigi's Mansion)
  - Lost Kingdoms 2 (.SAM + .PPS)
  - Rockstar San Diego (2003-2004) - AXHD
- Dead Rising (PC): missing looping
- .stz+.idx: unknown index format [Sylpheed (PS2)]
- PSQ+INT: subsongs + ? codec [State of Emergency (PS2), Evil Dead - A Fistful of Boomstick (PS2)]
- GSW+SND / VBC+SND: sound banks [Spiderman (GC/PS2)]
- VS/SVS: pitch calculation could be slightly different
- SE00 Mushihimesama sfx
- sbb+bkr: subsong format [P.N.03 (GC), Viewtiful Joe (GC), Resident Evil 4 (GC)]
 * interleave may change between games, no flag? (VJ: 4000, PN03: 2000)
- formats supported by GARbro
  * https://github.com/morkt/GARbro
- formats supported by foo_adpcm
  * BasiL-WPD sample files (*.WPD)
  * StudioMiris-WDT sample files (*.WDT)
  * Hayashigumi-KWF sample files (*.KWF)
  * jANIS-PX sample files (*.PX)
  * CLOVER-BW sample files (*.BW)
  * RAC IMA-ADPCM files from Star Trek: The Next Generation - A Final Unity PC game
- formats supported by towav 
  * 25 to Life (PC) .EMT (Ogg)
  * Crime Life: Gang Wars (PC) *.CMP
  * Emperor: Battle for Dune (PC) *.BAG
  * Full Spectrum Warrior (PC) *.SND
  * Hitman: Blood Money (PC/PS2) *.STR
  * Just Cause (PC) *.SAB
  * Made Man (PC) *.WWB
  * Nox (PC, "audio.idx")
  * Shadow of Rome (PS2) *.APS
  * Shield (PC) *.ASF
  * Tony Tough and the Night of Roasted Moths (PC) *.ADP
- various XMA
  * ?: [Are You Smarter Than A 5th Grader? (XBLA)]
  * ?: [Quake 4 (360)]
  * PSB: XBLA games
  * XWV: XBLA games [Bloody Good Time (X360)]
  * FFIR: alt XMA [Resident Evil 6 (X360)]
  * FUNl Men in Black: Alien Crisis (X360)]
  * STR: (raw xma?) [Legends of War: Patton (X360)]
  * ?: [Battlefield 4 (X360)]
  * SDNS:  [Call of Duty: World at War (X360)]
  * swa: [Star Wars: The Force Unleashed (X360)]
  * MUSX XMA [007 Legends (X360)]
- fix: incredible hulk pc fsb(?)
- kma files in Warriors: Legends of Troy?
- Climax SND subfiles [Rocket Knight (PS3), SH Shattered Memories (PS2)]
- at3 falcom psp games: loop in external text file
- Key .ovk ogg container for voices
  * https://github.com/liclac/LBTools
  * container, not really audio
- RayForce (Android) .asn: .mp3/.ogg container (loop list in the exe/so, in bytes)
- .bsf: multi DSP [Battalion Wars (GC)]
- .snd extra data+FSB [Climax games: Rocket Knight (PS3), Shattered Memories (PS2)]
- .sts/stm: Fur Fighters (PS2)
- Blitz Games sfx mini PS-ADPCM or GC-ADPCM.
- BFSTP: inside .bard in Switch games (very similar to BFSTM) [Zelda BOTW, Mario Kart 8]
- Samurai Shodown Anthology: adpcm + inf GCADPCM
- nst/rrds looping may be erratic in some Metroid Prime Hunters: First Hunt
- BINK: bink total samples is slightly off vs binkconv
- Opus SPS segmented: looping slightly off [Penny Punching Princess (Switch)]
- xma encoder delay bugs (not reading skips ok?): xwb xma1, eaxma, gtd (glitch at the beginning)
- FSB: crash nsane trilogy intro+main problems
- Ubi SB: splinter cell ps3 num_samples adjust like BAO Assassin's Creed
- Metro .ivb [Bomberman Jetters, Dance Summit 2001 Bust A Move (PS2)]
- Project_IGI .wav with ILSF interleaved DVI IMA
- AI War Fleet Command music 128000h?
- FSB: "Hard Reset which has loop end set to some odd values on all on jingles"
- layers diff sizes:
  "In the game Osmos, one of the tracks seems to be split into 5 different
   files, but 2 of the files are 12 seconds long and 3 of them are 3 seconds 
   long. And it sounds like the 3 second long ones would loop 4 times for 
   each time the 12 second long ones would."
* load xsb to load .xwb: Stage01.xsb + Music.xwb, Stage02.xsb + Music.xwb 
  * how to set up?
- FF11 PC: some files have non-encrypted frames at the end: music069.bgw, music071.bgw, music900.bgw  
- acb+cpk (as .awb), found in Metal Gear Solid 3DS, Ace Combat 7
- NXOPUS .opus should not follow sample rate in header?
- mta/mta2: tracks may be better as subsongs 
  - tracks can have channel layout
  - some plugins can't play subsongs though
- moclip, movie demuxer
- Call of Duty: Advanced Warfare .pak mushed FLAC
  - https://forum.xentax.com/viewtopic.php?f=17&t=15078
- Picmin h4m with afc
- Ubi BAO: support baos with hashed names (open files with name-to-hash)
- EA Schl: buggy files (Monopoly, Trivial Pursuit, Hasbro Family Game Night)
- Scooby-Doo and the Spooky Swamp (Wii)
- xss: blossom tales switch missing some names
- MIH cleanup
- RIFF bad format should fail faster > maybe check RIFF is numberic
- FSB3: wrong full loops [Heavenly Sword]
- imuse: add chunk subsongs
- Monster House PS2 
- move adx key detection code to adx_keys.c
- webm support
- improve acb loading speed

***

**unsupported/buggy codecs**
- PS-ADPCM/XA: not fully accurate (implementations vary, see xa_decoder.c)
- tri-ace PS2 MDCT codec [Star Ocean 3, Valkyrie Profile 2]
  * https://github.com/Nisto/pk3dec
  * https://pastebin.com/Zcv5XfjV
  * https://pastebin.com/2TgHKQ3T
- ESS: unsupported Eugen Systems' games [RUSE, Wargame, Act of Aggression]
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=15423
- Codemasters ADPCM: unsupported [DIRT, GRID]
  * decoder: http://forum.xentax.com/viewtopic.php?f=10&t=13681
- Evolution engine sound [Warframe, Darkness II, Star Trek, Dark Sector]
  * http://forum.xentax.com/viewtopic.php?f=17&t=13701
- Fahrenheit/Indigo Prophecy ADPCM: unknown IMA variant
- MED: Missing IMA 3-bit ADPCM
- Guitar Hero 2 last stream of half frame rate ignored in some files
- reset_mpeg may need to work like flush_mpeg (to be tested)
- .mediastream_s files in Watchmen: The End is Nigh
  - Ogg streams in PC
  - MPEG streams in PS3
- BINKA: bink audio [Titanfall 2, Scribblenauts DC, Apex Legends]
```
0x00: magic
0x04: channels?
0x05: channels?
0x06: sample rate
0x08: samples?
0x0c: size?
0x10: data size (sometimes - 1?)
0x14: elems in table (5D2)
0x16: 2/4?
0x18: frame size table (or seek offset) (size BA4 / 2 = 5D2 elems)
0xbbc: data

frames:
0x00: 0x9999 sync
0x02: frame size (not including 0x04 header)
0x04+ data

uses rdft mode only (seems untouched vs bink video's audio)
```
- Ubi LyN MPEG: some files decode silence in one channel of the last block (extraction defect?)
- Juiced 1/2 (PC): use giant .dsb WMA and some kind of offset of unknown format to locate sections
- sneo: mutant Ogg with external? Vorbis codebooks (S-Neo Dreamcast games)
  - Kimi ga Nozomu Eien
    - OggVorbis Decoder v1.00 for Dreamcast Programmed by S.Nakamoto(S-NEO)
    - vorbissneo / Xiphophorus libVorbis I 20011231 / BCV_huff_book_line_NNNxNN_classN
  - Aikagi, Majo no Ocha Kai, Tamakyuu
    - OggVorbis Decoder for Dreamcast v1.20 Programmed by S.Nakamoto(S-NEO)
    - vorbissneo / Xiph.Org libVorbis I custom 20021109 / vorbisS3 [V1.0 RC3]
- Metal Gear Solid Twin Snakes strange voice ogg
- FFmpeg bugs:
  - simulated looping, potentially buggy with unknown formats
  - simulated Opus encoder delay
  - simulated ATRAC3 encoder delay
  - wrong encoder delay: ALAC, MP4, etc
  - wmapro end samples wrong
  - xwma 1ch 32000hz wrong (wma looks ok)
  - "-Wcast-align" not working (can't do aligned/unaligned memory)
  - inverted signal in ATRAC3 decoding
  - very poor low bitrate OPUS decoding
  - don't seek at all in some formats like .smk (even on video players)
- opus number of samples maybe fixed for all frames
- XVAG MP3 Surround: unknown actual 2ch > 6ch mapping
- fsb multichannel at9/celt faulty in some configs (unused?)
- Wwise DSP ADPCM aligment in ParseAdpcmHeader
- adventure games in scummvm
  - Tinsel adpcm: Discworld, Discworld 2: Missing Presumed ...!?
    - https://github.com/scummvm/scummvm/blob/master/engines/tinsel/adpcm.cpp
  - Last Express:
    - https://github.com/scummvm/scummvm/blob/master/engines/scumm/he/sound_he.cpp
  - etc
- Ubi SB/BAO? weird XMA1 with wrong counter in XMA1 block header, has issues in FFmpeg
- dsp: could try to reject .dsp with too much data (accounting some padding) to be mono
  * problem: some headers lie about nibble counts [ESPN 2002 ]
  ```
  if ((header.nibble_count / 2) + 0x4000 < get_streamfile_size(streamFile) - 0x60)
      goto fail;
  ```
- EALayer3: free bitrate misdetected by mpg123 at times
  * force free bitrate for ealayer3 by sending fake 2 free silent BR packets?
- dsp ratatouille (possible not), idsp_ie and rws also pad DSP / trim samples
- wma_get_samples wrong for 6ch 00000162 xwma konami
- KTAC: unknown Koei Tecto audio codec
  ```
  0x00: KTAC
  0x04: version? (always 0x01000000)
  0x08: file size
  0x0c: start offset
  0x10: data size
  0x14: codec version
  0x18: sample rate
  0x1c: num_samples
  0x20: channels
  0x22: samples per framesize?
  0x24: related to skip samples?
  0x28: related to table size? (codec 2)
  0x2c: related to table size? (codec 2)
  ...
  0x38: table offset
  0x3c: table size
  table:
  0x00: frame size N (vbr)

  codec 0: Kin'iro no Corda 3 (Vita) bgm
  codec 1: Kin'iro no Corda 3 (Vita) voices, Attack on Titan Escape from Certain Death (3DS)
  codec 2: Dynasty Warriors (PS4)
  ```
- add G1L with other formats? (kovs, etc)
- ealayer3 cases lots of restarts
  - complex to fix ATM, would need to save granules
- ADX: hipass calculations maybe not exact (check CRI decoding)
- ADX: figure out frame size value what does exactly
- some decoders should be implemented in float math (MTA2, HEVAG, EA-XA, etc)
- XA: decode probably should be like snes brr or using int math
- ADPCM (ex. psx) use hist_16/32 more consistently
- FFmpeg less frames to detect? use less IO buffer?
- PSX optimize: maybe upper filters just set 0s in table
- rename raw metas to `raw_xxxxx`? `init_vgmstream_pc_al2`
- HCA detection maybe test all keys pass to avoid re-buffering the file
  - fails fast most of the time though
- .xwb: strange DSP (2-bit?) [Blossom Tales (Switch)]
- ffmpeg glitches in XMA1  [Guitar Hero III (X360)]
- PSX test frame end: .vag with 0s in interleave
- westwood clean decoder/meta
- clean psx decoding old, doc about clamping
- ima/xbima/msima/msadpcm optimize frame read
- fsb slow loop: add waypoints? (sample, offset)

***

**encryption**
- SCD v1: unknown XMA encryption [Final Fantasy XI X360]
  * https://hcs64.com/mboard/forum.php?showthread=48142
- ABBP: encrypted content? [Final Fantasy Agito (Mobile)]
- Rome 2 Total War: XORed WEMs
- new Wonder Boy .fish (blowfish?)
- Tales of Asteria
- Super Mario Run
- AWC: missing encrypted PC variation
- .rpgmvm: RPG Maker MV files M4A (iOS/Android?), XOR'ed with 0x10 key in System.json
- Rock band (PSP) encrypted .ATM 
- Guitar Hero Legends encrypted *.wem 
- idolm@ster 2 X360: RIFF encryption
- .sec SITERSKAIN: xor encrypted?
- AKB: decryption functions found in sound lib (ex. Final Fantasy Agito libsdlib_android), no games known
- Zone4 .sod strange character swap table
- Contra Evolution .ogg 
- Darkwind (PC)
- Pia Carrot e Youkoso GO Summer Fair (PS2) and games from the same company

***

**code cleanup**
- meta: segfaults/div by zero on bad headers
  - fuzzy testing could help, but many bugs trigger only by having an exact field to 0
- coding: buffer overflows on bad data
  - shouldn't happen anymore but codecs could use some fuzzy testing
- layout: infinite loops with invalid data
  - needs more tests
- str functions: not used correctly (hard), buffer overflows in (less probable) cases
  - would need to unify how strings are processed
    - though using non-standard functions may be confusing
  - concatn change for str_concat which calls functions
  - try to use str* when possible (optimized)
- performance: static inline (ex. `read_x`) bloat?
- streamfile: excessive buffer copying, maybe could be improved
- api: needs some actual API
  - make vgmstream easier to compile as DLL (opaque structs, get_option(x))
  - opaque struts could go to coding.h
  - extract info: ffmpeg_get_info(data,&channels, &sample_rate, ...)
- api: codec struts should be opaque most of the time with extractor functions
- organization: better `.h`
- organization: compilation units need to be better defined and separated
- plugins: seek code slow (extremely complex to fix)
- sample buffer: structure
  - should support pcm16 and float (MPEG, XMA, etc)
  - manages copying to/from other buffers
  - give pointer to external plugins, so improve copying
  - also use "sample_t" instead of "sample" (subtle shadowing bugs)
- global: remove stack_alloc.h in the future 
  - kept around in case it's useful for quick C99 > c89 fixes?
- blocked: add sub-interleave and remove _int decoders
- streamfile: remove bar streamfile
- clean: use AICA step rather than index
- global: frame_size for psx-cfg, adx, ms-ima, mtaf
- fix/simplify layout decision in GENH
- fix: dsp_bytes_to_samples, DSP frames can end before 0x08?
- remove: .ace (zip format)
- clean MP3 decoder (use next block offset and consume)
- type soup: 
  - size_t is unsigned but off_t signed (subtle substract bugs)
  - code mixes unsigned and signed types
  - using 64b always performs worse if compiled as 32b
  - use custom type?
    - maybe def fsize_t and foff_t and both same type?- bigfiles: streamfile can't go over 2gb as off_t is 32b signed if 
    - could be confusing, standard stuff is always preferable
- compiled as 32b
  - force off64_t: slow in 32b
  - use size_t: problematic for existing code
  - use unsigned off_t: may work but non-standard?
    - check code doesn't expect off_t to be negative (probably not)
- organization: put .dll in subfolders
  - also prepare for .lib and 32/64 bit .dll
- substitute streamfile->open and other direct calls with accessors
- read helpers: read_u16ve(x,y,be)
  - reader, could pass externally
    - worse performance due to callbacks, probably ok in metas
  - `vgmstream_reader r = init_reader(sf)`
  - `vgmstream_reader r = init_reader_buf(buf) //same with buffer`
  - `r.set_endian(r, be)`
  - `r.s16(r, 0x00), r.u16(..), r.u16be(..)`
  - `r.s16o(r) //reads from internal offset`
  - `r.seek(r); r.s16o(r) //moves internal offset`
  - `r.set_offset(r, 0x100); r.s16(r, 0x0) //clamps reads from 0x100+4` 
- rename num_streams > stream_count
- clean unnecessary VGMSTREAM variables (ws_output_size)
- interleave_short_frame won't work in many cases of variable frame size (rarely used in practice)
- block_layout weird/incorrect behaviour when frame_size/samples_per_frame is 0
- coding_CBD2_int not actually used, bad name
- clean brstm/rwsd/cstr
- simplify decoder / add new feed layout
  - let vgmstream have it's own sample buffer
    * give access to this buffer with a sbuf_t type
    * decoders may set sbuf_t to its own internal buffer if generic buffer doesn't work (same for mixing)
    * if plugin needs its own buffer, use manual copy from internal buffer to external buffer
    * allow setting target_samples so it can be called a bunch of times (won't do over max)
  - plugin calls render: outputs samples done
  - plugin extracts and sends samples N times
  - check rockbox source to simplify decoders
  - ? allow calls of less samples than block: can be used to simplify discard?
- use read_streamfile(size=0) to set offset? kill get offset?
- player.c: add 'player' so plugins only have to set stuff
- streamfile buffer init not make bigger than filesize
- tags: foobar cache tagfile / improve speed
- get_blocked_samples
- hca optims:
  * unpack frame first unpack then decode
  * read big buffer in a single time? (probably not useful)
  * maybe: don't test clips, make a sublist of possible good enough keys first
  * map crc > keys (lame)
  * skip crc check
- codec/bitrate breaks when load segmented stream as a part of another segmented stream
- missing channel layout: add xma, various places with ffmpeg, mta2?
  - redo xma init'ing like atrac3
- ffmpeg: reject some extensions to ensure they play in proper meta?
  - or only accept certain extensions (flac, mp3, aac, etc)
- plugin: Improve applying plugin config to avoid having to reapply on reset
- rename switch opus to nxopus/opusnx?
- aligned reads performance: 
  - https://www.kernel.org/doc/Documentation/unaligned-memory-access.txt
  - https://blog.quarkslab.com/unaligned-accesses-in-cc-what-why-and-solutions-to-do-it-properly.html
- test bad block read outside file to see if blocked works fine
  * fix by not reading past last block, or doing lazy reads, also use to find rogue negative values
  //todo detect next block offset == current block offset
- clean utf code
- cleanup
  - remove sample typedef with sample_t
  - config_t config: has related to config + funcs
- types
  - fix more shadowing
  - replace long with int32 (64b compilations)
  - typedef off_t and size_t
  - static enum?
  - change STREAM_NAME_NAME > vgmstream.stream_name_size 
- init vgmstream from ffmpeg? (opaque struct)
- Buffer: optimize rebuffer
- drmemory: 
  - ffmpeg handle leak?
  - mpg123 "initialized read" bug
- optimizations
  - fread give buffer access if small enough? (less copying)
  - fseek optimization
  - gcc use: -msse, -msse2, -msse3, -march=native (not too noticeable, maybe for some decoders/mixing)
    - `gcc -Q --help=target`
  - optimized planar to mixed with unrolled loops
- C type _t reserved name?
- fades: pre-create coefs in table + (doesn't need precision, non audible)
- ring buffer (unit 1kb) to improve rebuffer?
- try ubsan/valgrind/etc in Linux
- Use temp sample buf only when samples to do smaller than buf

- micro optimizations in tight loops (probably not useful due to compiler optimizations):
  - minimize jump/branches
  - avoid repeated flags tests/operations/ifs/etc
  - access arrays sequentially
  - less casts
  - predictible loops / order ifs more likely first
  - look up tables not always faster (cpu cache miss)
  - nibble_shift could shift ^= 4 to rotate
  - simplify pow/sqrt/etc
  - memsets / struct something foo = {0} beware
  - modulo is slow (implicit div), optimize with fixed values
    - pow2 constants faster than free values (simplified to & x-1)
  - for unroll: stereo codecs could be faster if parsed 2 channels at the same time, 
  - use smaller size tables ex int8_t rather than 16
  - (sample & (1 << i)) use (sample & (1U << i)) to avoid implicit casting
  - float literal always use n.nf (outside tables)
  - union performs worse (prevents some register optimizations)
  - (i&1)==1 maybe better than !
  - LUT not useful if only used once per function (cache trash)
  - LUT maybe not-static is faster (copied to function stack)
  - LUT may prevent vectorization
  - better than multiple checks? (Day & (Tuesday | Wednesday | Friday)
  - unneccesary masking (a & ff)
  - clamp loop instead of bound check
  - 64b func calls faster
  - many mispredicted branches slow (patterns are predected too)
  - init once: static const double log2 = log(2.0); ..
  - keep together functions used often (CPU cache)
  - const int were possible
  - better 1 struts with a,b thatn 2 arrays a[] b[] (memory kept together)
  - buffers always size^2
  - `-fno-builtin` may improve performance in some cases
  - reorder some instructions for parallel calculations
    - float y = a + b + c + d vs y = (a+b) + (c+d)
      - not auto due to worse rounding (but done with -ffast-math)

- style: standardize and clean verbosity
  - Var num;  // Double space before comment
  - TODO in caps?
  - pointer order: (Linux kernel style)
    - type* func_name(type *arg, type const * const arg2, type *p_output_arg, void *arg)
    - type *arg = ...
    - ? int* restrict a /* ok */ int restrict *a /* ko */
    - ? char *a[100];
    - void (*fn)(int)
  - streamfile > sf, buffer > buf /  buf_size, dst/src, ...
  - custom streamfile setup
  - etc
  - names: step_size, step_index ...
  - names: sample_buffer / data_buffer /etc (see atrac9)
  - less function parameters (too many = can be split)
  - Bitmask:  ~15 more readable than 0xFFFFFF00 ?
  - constants
```
    const int max = 15;  //consumes memory
    int a[max];  //Invalid declaration outside of a function
     
    enum { max = 15 }; //doesn't consume memory, but only ints
    int a[max]; //OK outside
    
    #define MAX 10 // can be any type, less clean, but beware using () ex #define MAX (10*10)
```

- profiling
  - manual tick counts
  - http://www.codersnotes.com/sleepy/
  - https://software.intel.com/en-us/vtune
  - http://gpuopen.com/compute-product/codexl/
  - https://marketplace.visualstudio.com/items?itemName=ArtemGevorkyan.MicroProfilerx86
  - https://marketplace.visualstudio.com/items?itemName=ArtemGevorkyan.MicroProfilerx64x86

- types/signedness
  - #define contants also make unsigned
  - mixing type can lead to bugs and weirdness
```
    // all unsigned
    if (available – size >= optional) //BUG when available < size
    
    // all signed
    (available >= optional + size) //BUG when optional + size too big

    //not very common tbh
    for (unsigned int i = 10; i >= 0; i--) ; //BUG: infinite loop
    for (unsigned i = 10; i != -1; --i)
    
    if (unsigned i != -1) //???
    
      - beware int > size_t in lib calls (bound checking)
    //beware bound checking
    if (length <= 512) {
        memcpy(buffer, data, length); //length <1
```
  - other langs don't support unsigned types
  - semantic: ordinal values may be unsigned, bitmasks unsigned
  - undetected overflow/underflow: unsigned/signed only changes error cases around
  - beware signed to unsigned implicit conversions
  - don't use unsigned for info that something shoulnd't be negative?
  - unsigned add may generate extra code for wraparound
  - file size is also an offset
  - size_t v = MAX, v = v*v ?? same signed
  - foff_t, fsize_t ?
    - MAX_SIZE? PRix for printing?
    - (foff_t)i must cast
  - array indexing isn't unsigned as index can be negative: 
    - a[10], b=&a[8], a[-1] = 1 //perfectly ok
  - size_t is the result type of the sizeof operator
    - "size_t to represent a size in bytes helps making the code portable"
  - don't use int to set 32b values? sample rate? (embed systems use 16b int)
  - off_t "represent file sizes"
  - off_t is posyx?
  - performance penalties for using u8s and u16s as loop sentinels
  - int in 64b vs size t?

- beware integer promotions
  - any op long double = long double
  - any op double = double
  - any op float  = float
  - any +  long  =  long (if any is lesser than long)
  - any op int = int (if any is lesser than int)
  - short + short = int  
  - unsigned + unsigned = unsigned
  - signed + signed = signed
  - signed + unsigned = unsigned

- UB (assumed to not happen by compiler, may be ignored or crash or anything, should not trigger)
  - callFunc(getA(),getB()) > getB() can go before getA()
    - "unspecified behavior" rather than "undefined behavior"
  - memcpy in overlapping buffers
  - overflows, bad pointer refs, etc
  - C99 standard has a list of undefined behaviors in appendix J.2
  - a[i] = i++;
  - buffer overflow
  - shifts overflow: int64_t i = 1; i <<= 72
  - negative shifts: i << -10
  - signed overflow 
    - unsigned overflow is defined and wraps around
  - casting float to int unrepresentable values
  - various things that compiler should warn (ex. not return'ing in a non-void function)
  - referencing NULLs: beware compiler optimizing UBs
    - int val = struct.a; if (struct==NULL) {...} //if is removed since struct 'asserts' non-nullity

- rename stream to subsong? num_streams > subsong_count?
- improve malloc/calloc bound checks (possible to alloc big amounts)
- use `.c.inc` for include files?
- Plugin-like decoders
- fix printf 64b printf (%zu or PRIx64)
- improve c regex/wildcard for pairs: msf/xwb/acb/dual stereo/etc
  - https://www.cs.princeton.edu/courses/archive/spr09/cos333/beautiful.html
- maybe compile with ndebug _ndebug flags
  - https://cheatsheetseries.owasp.org/cheatsheets/C-Based_Toolchain_Hardening.html#gccbinutils
- add flat_layout and none_decoder for cleaner handling of nothing set
* test compile 64b (more registers = faster?)

**new features**
- readme: clean extensions and put formats
- tags: create RIFF with comment tags (ID3)
  - https://www.blisshq.com/music-library-management-blog/2016/02/16/music-players-support-wav-tags/#comment-2518539287
  - https://hydrogenaud.io/index.php/topic,88857.0.html
- EXESTREAM: call external decoders (to allow looping)
  - slow, dangerous (maybe use a exe crc list)
- upload test suite (cleanup needed)
- AIMP plugin: https://github.com/lltcggie/vgmstream/tree/aimp
- missing formats with names: GSB+GSP, XA30 (utf16)
- xmplay split
  - https://hydrogenaud.io/index.php/topic,110099.0.html
  - https://hydrogenaud.io/index.php/topic,42720.0.html
  - https://github.com/mudlord/xmplay/blob/master/xmp-gme/xmp-gme.cpp
  - https://ssz.bitbucket.io/input_plugins.html#sid
- xmplay tags
- use DLL delayed loading configurable during compile (substitute functions)
- automate changelog?: https://github.com/ifcaro/Open-PS2-Loader
- TXTH: add xor key (IQ Remix)
- automatic/default channel mapping
- winamp: for $AUTOTRACK doesn't like TRACKNUMBER (more common) and wants TRACK
- add plugin proper logging
- codec: silence/dummy codec for Ubi SB/BAO / txth?
- TXTH possible changes
  - change the parser so all parameters are calculated at the end so it acts more like a config and less like a script
  - change sample_type to an inline solution (num_samples = 0x1000 bytes? 0B1000?)
  - remove unused codecs? (coding_PCM8_U_int? IMA4?)
  - remove unused codec modes? (atrac3 joint stereo?, dsp byte interleave?)
- better version numbering: commit new version when creating a release (date version?)
    - buggy r1020 version numbers (git --describe)
- pc exes: http://gamecopyworld.com/
- TXTH: siren14 for .s14?
- universal seeking code that also skips looping and stuff
- mixing: output channels don't show if mixing not init?
- mixing: add repeating fade?
- TXTP: bmp = N, time 10B = beats
- TXTP: segments overlay
  * segment1
  * segment1 # overlay 32 beats
  * segment2 # overlay 16 beats
- TXTH: chunk_skip to skip N bytes at start/end
- TXTH/TXTP: force internal name?
- TXTH: dsp coefs read immediate like other formats instead of using last header_file
- loop list: name_list for ogg/fsb and few others than loop?
  - could also rename + use regular txth or force txth first somehow  
- TXTH: loop threshold, loop samples max
- TXTH: first interleave (mojipittan ps2 first block)
- calculate codec_bitrate for CBR codecs: 
  - maybe let codecs set frame_size (ex. NXOPUS)
  - get_frame_size can't be used since some VBR codecs report frame_size (ex. FFmpeg)
- TXTH: math inside offsets @(0x10 + 0x04)
- TXTH: dechunking with variable size
- TXTP: set time final exact for easier calculations
- TXTP inline segments/layers (for mini/virtual txth)
  - file > file: segments
  - file : file: layers
  - multichars for windows support?
- TXTH: hist for IMA (needed?)
- non blocking IO in C
- read_buffer(**buf, size) to get streamfile buffer for faster reads
  - worth? decoders should read full frames anyway
- vgmstream player: pass meta cache to avoid re-reading subsong files again
  > for big subsongs, ex. cache total_subsongs and file offsets
  > may set vgmstream->(void*)cache, cache_size, that may be read/copied externally and passed to meta
  > subsongs not always called one after other, queue cache? (in case of txtp)
- don't compare size_t to 0xFFFFFFFF due to size in 64b (use SIZE max?)
- codecs: decode/sample_state_t with samples_discard/consume/filled
- set buffer size when calling open_streamfile
- streamfile buffer: snap aligned for less re-reads
- xma: add open function like atrac3 (read mappings, fix samples + return)
- init: pass meta_context_t (sf, reader, ext/ext_size, cache, etc)
- FILE optimizations
  - test multiple buffers but same FILE vs different FILEs
  - test not duplicating FILE (faster vs reusing?)
  - test lower ffmpeg memory (0x10000)
- cache: Improve !tags.m3u performance, add void* for bigfiles (see cog)
  - foobar > test if has meta = dont load tags
- called twice: setup_state_vgmstream(vgmstream);
- describe cleanup
  - change "metadata from" to "metadata", "stream total samples" > "stream duration"
  - move describe to info.c
- is_id4 and helpers? test_u32be(val, "loop")
- companion files for bank loaders like mpf
- _tgc raw parser move lower priority?
- ffmpeg crap
  - request_sample_fmt for opus float (in the codecCtx, before initializing the decoder)
  - add seek accurate flag for ogg? (loop)
- TXTP: some kind of remap ea that would change FL FC FR BL BR LFE to standard FL FR FC LFE BL BR
- TXTP/etc cleanup: array_grow(**ptr, etc)
- clean block layout multilayout crap:
  - add block layout
  - on setup vgmstream move layout to sublayout
- crosstrack/crosslayer can be optimized with padding
- TXTH: remove double extension (.wav.adpcm.txth) in favor of name table
- TXTP: refcounted streamfile for massive opens
- TXTH: first block interleave: .scd dsp, REGN, mojipittan ps2
- TXTH: add examples using *.hdr file
- remove vcproj
