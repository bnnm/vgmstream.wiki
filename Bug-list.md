# KNOWN BUGS / DEFECTS / OTHERS #

To be fixed, probably.

## general
- some formats loop_end may be 1 sample off, depending if loop end means "loop after playing this sample" or "loop when reaching this sample" 
  - ex. some files suspiciously use "loop_end=123455, num_samples=123456")
- ADPCM variants (ex. DSP, IMA, PS-ADPCM) may need to preserve history when looping (hard to test)
- coding_utils: ffmpeg_make_riff don't always create proper RIFF headers (ok for now but may break if FFmpeg changes stuff)
- encoder delay to be researched/fixed:
  * XMA: most formats should be fine work but there may be bugs
  * ATRAC3: GSB+GSP, RXWS, tri-Ace AAC, VAWX, XWB
  * MPEG: SCD, XVAG, MSF (probably not used)
  * ATRAC9: various
- average bitrate is borked for some metas with subsongs
  - segments + layers have incorrect bitrate (EAXMA loop)
  - complex .txtp mixes
- plugins: seek code could be faster (to be improved after fixing general pipeline)
  - FSB/Wwise Vorbis: looping uses discard seeking, slow
  - noticeable on slow system when loop start is well into the file, ex. The 25th Ward's SLV_11
  - should read seek table
  - use vorbis_packet_blocksize to get samples to skip
    - https://kaworu.ch/blog/2013/09/29/writting-ogg-slash-vorbis-comment-in-c/
- extensionless files don't work inside folders with extension in foobar ("folder.etc/file", "folder.etc\\file")
- mpg123 forces endianess/aligment in 8-bit buffer, problematic with some systems?

## components
- make: ZIP target should include licenses (problematic Win support)
- foobar: can't write to wave virtual txtp
- winamp: unicode build problems with UNICODE Windows flag (MSVC default)
- winamp: improve conversions wpath to path, etc
  - https://github.com/winamp-libre/winamp-libre-archive
  - https://github.com/maxim-zhao/in_vgm
  - https://hydrogenaud.io/index.php/topic,46824.0.html
- audacious: some compiler warnings could be improved
- audacious: missing C flags? "-O3 -ffast-math" etc
- test.exe: files with unicode names don't work in Windows CMD (messy to fix and preserve multiplatform code)
  - wmain/WinMain: get wchar args, convert to utf8 (MultiByteToWideChar), pass to normal main
  - internally use utf8
  - when opening new files (WSTREAMFILE?), convert and use _wfopen
  - printf convert to widechar before print too?
  - https://github.com/thpatch/win32_utf8
- test.exe: name is dumb and error-prone

## meta
- XWB XMA: XACT v35/36/37/39 not tested (exists?)
- XWB MSADPCM: XACT2 looping not tested (exists?)
- OGL Vorbis: num_samples in non-looping files is a bit off (approx calcs)
- FSB5 PCM24/PCM32/OPUS: not implemented/enabled (no known games)
- FSB4, VAG, Wwise, XWB: sfx or some tracks may loop when they shouldn't due to how loop detection works
- EA EAAudioCore formats (SNR+SNS, SPS, SNU)
  - some EALayer3 discard modes are not 100% correct ATM (hard to test)
- RD03: wrong last shortblock
- VXN: segments could be played in the same stream instead of subsongs? (unknown format)
- FF11/FF12/etc: movies using PSX_configurable or some type of compression?
- Dead Rising (PC): missing looping
- .stz+.idx: unknown index format [Sylpheed (PS2)]
- PSQ+INT: subsongs + ? codec [State of Emergency (PS2), Evil Dead: A Fistful of Boomstick (PS2)]
- VS/SVS: pitch calculation could be slightly different
- sbb+bkr: subsong format [P.N.03 (GC), Viewtiful Joe (GC), Resident Evil 4 (GC)]
  - interleave may change between games, no flag? (VJ: 4000, PN03: 2000)
  - txth?
- .kma Koei files in [Warriors: Legends of Troy (X360), others?]
- .bsf: multi DSP [Battalion Wars (GC)]
- .sts/stm: Fur Fighters (PS2)
- BFSTP: inside .bard in Switch games (very similar to BFSTM) [Zelda BOTW, Mario Kart 8]
- nst/rrds looping may be erratic in some Metroid Prime Hunters: First Hunt
- BINK: bink total samples is slightly off vs binkconv
- Opus SPS segmented: looping slightly off [Penny Punching Princess (Switch)]
- xma encoder delay bugs (not reading skips ok?): xwb xma1, eaxma, gtd (glitch at the beginning)
- Ubi SB: splinter cell ps3 num_samples adjust like BAO Assassin's Creed
- Metro .ivb [Bomberman Jetters, Dance Summit 2001 Bust A Move (PS2)]
- FSB: "Hard Reset which has loop end set to some odd values on all on jingles"
- layers diff sizes:
  "In the game Osmos, one of the tracks seems to be split into 5 different
   files, but 2 of the files are 12 seconds long and 3 of them are 3 seconds 
   long. And it sounds like the 3 second long ones would loop 4 times for 
   each time the 12 second long ones would."
* load xsb to load .xwb: Stage01.xsb + Music.xwb, Stage02.xsb + Music.xwb (needs txtm)
- FF11 PC: some files have non-encrypted frames at the end: music069.bgw, music071.bgw, music900.bgw  
- mta/mta2: tracks may be better as subsongs
  - tracks can have channel layout
- moclip, movie demuxer
- Call of Duty: Advanced Warfare .pak mushed FLAC
  - https://forum.xentax.com/viewtopic.php?f=17&t=15078
- Ubi BAO: support baos with hashed names (open files with name-to-hash)
- EA Schl: buggy files (Monopoly, Trivial Pursuit, Hasbro Family Game Night)
- Scooby-Doo and the Spooky Swamp (Wii)
- xss: blossom tales switch missing some names
- RIFF bad format should fail faster > maybe check RIFF is numeric
- FSB3: wrong full loops [Heavenly Sword]
- webm support
- fix elder ring bk2 (bug in ffmpeg)
- .fsb nsane trilogy segmented may need needs real loops (#E that save config)
- mkv https://www.programmersought.com/article/36687545957/
* Beyond Good and Evil (GC)[DSP] weird old vs new


## unsupported/buggy codecs
- Picmin h4m with afc
- PS-ADPCM/XA: not fully accurate (implementations vary, see xa_decoder.c)
- ESS: unsupported Eugen Systems' games [RUSE, Wargame, Act of Aggression]
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=15423
- Codemasters ADPCM: unsupported [DIRT, GRID]
  * decoder: http://forum.xentax.com/viewtopic.php?f=10&t=13681
- Evolution engine sound [Warframe, Darkness II, Star Trek, Dark Sector]
  * http://forum.xentax.com/viewtopic.php?f=17&t=13701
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
  - can't seek at all in some formats like .smk (even on video players)
  - mistakes in ADPCM codecs like DIV vs SHR in MSADPCM (not used, just warning)
  - seeking to zero breaks encoder delay and other stuff in various codecs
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
- wma_get_samples wrong for 6ch 00000162 xwma konami
- KTAC: buggy mode 1
- ealayer3 causes lots of restarts
  - complex to fix ATM, would need to save granules
- ADX: figure out frame size value what does exactly
- some decoders should be implemented in float math (MTA2, HEVAG, EA-XA, etc)
- XA: decode probably should be like snes brr or using int math
- ADPCM (ex. psx) use hist_16/32 more consistently
- FFmpeg less frames to detect? use less IO buffer?
- PSX optimize: maybe upper filters just set 0s in table
- .xwb: strange DSP (2-bit?) [Blossom Tales (Switch)]
- ffmpeg glitches in XMA1  [Guitar Hero III (X360)]
- westwood clean decoder/meta
- clean psx decoding old, doc about clamping
- ima/xbima/msima/msadpcm optimize frame read
- .ogg in Undertale have malformed granulepos in several of the files
  - would need detection to set discard seeks

## encryption
- SCD v1: unknown XMA encryption [Final Fantasy XI X360]
  * https://hcs64.com/mboard/forum.php?showthread=48142
- Rome 2 Total War: XORed WEMs
- new Wonder Boy .fish (blowfish?)
- Tales of Asteria
- Super Mario Run
- AWC: missing encrypted PC variation
- .rpgmvm: RPG Maker MV files M4A (iOS/Android?), XOR'ed with 0x10 key in System.json
- Rock band (PSP) encrypted .ATM 
- Guitar Hero Legends encrypted *.wem 
- .sec SITERSKAIN: xor encrypted?
- Zone4 .sod strange character swap table
- Contra Evolution .ogg 
- Darkwind (PC)
- Pia Carrot e Youkoso GO Summer Fair (PS2) and games from the same company
- Guitar Hero 6 Warriors of Rock custom? FSB encryption

# KNOWN ISSUES

Not always possible to fix, not really a bug, too hard/time consuming, or low interest cases:

## ignored general issues
- dual extensions (ex. ".cdk.wav") not supported
  - not many known
- code: performance could be improved, generally unsafe/brittle 
  - now very interesting or useful, improved little by little
- code: warning with disabled external libs could be improved 
  - wrapping more stuff into would result in uglier code just to catch
  - preferably should not disable in meta, but in decoder (init_x fails if not implemented)
    - should set a init_x callback to "noop" (same for other decoder calls)
- Gamecube games (unlike Wii) sample rate should be slightly higher due to a hardware bug
  - instead of 48000/32000 it's closer to ~48043/32029
    - https://dolphin-emu.org/blog/2017/11/03/dolphin-progress-report-october-2017/
    - https://github.com/dolphin-emu/dolphin/pull/6040
  - can't detect in many cases Wii or GC, and not all games are coded expecting this (ex. Killer7 would sound faster vs PS2)
  - some formats already have sample rate 0xBBAA/48042, acknowledging this (h4m videos)
  - should just override with TXTP
- audacious: can't support virtual txtp
  - blocked by probe.cc
- xmplay: no config dialog
  - no requests to fix it...
- xmplay: can't use subsongs
  - use TXTP
  - xmplay expects that channels/sample rate doesn't change, which isn't realistic for vgmstream's subsongs
  - see xmp-gme for a possible example
  - accepts ":// (file).txtp" if flag XMPIN_FLAG_OWNFILE is set
- xmplay: extension list bigger than ~1000 crashes the options panel (~v3.8.2.17)
- xmplay: GCC linking can be improved (GCC complaints)
  - not important (check openmpt for tips)
- xmplay split
  - https://hydrogenaud.io/index.php/topic,110099.0.html
  - https://hydrogenaud.io/index.php/topic,42720.0.html
  - https://github.com/mudlord/xmplay/blob/master/xmp-gme/xmp-gme.cpp
  - https://ssz.bitbucket.io/input_plugins.html#sid
- xmplay tags
- OS: Linux can't open companion with different case
  - hard and messy to fix, rename/symlink as needed
- AIMP plugin: https://github.com/lltcggie/vgmstream/tree/aimp

## ignored meta issues
- Wwise: some XMA files have loop points even for jingles
  - use *wwiser* to properly handle XMA
- MSF MPEG: strange-sounding bgm_001.msf found in Caladrius Blaze
  * happens also on PS4 AT9, may be encoded like that?
- Fahrenheit IMA partitio:
  - filesystem too complex, no useful doc, too time consuming 
  - https://github.com/rutsky/fahrenheit_music_extraction
  - Fahrenheit/Indigo Prophecy IMA ADPCM
- MUSC: clicks every new block? decoding problems? [Legend of Spyro: Eternal Night (PS2)?]
  - still a bug?)
- various sound bank (sfx only), not too interesting and usually can be handled with .TXTH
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
  - .xb+xh XABb [Seven (PS2)]
  - Sony PS2 XVAB (.xv), XSEH (.voi, .v, .se) [Sony framework SFXs, like RXWS]
  - .bnk [Stormfront games]
  - Monster 4x4 World Circuit GSB/GWB/GWD files
  - .aw/bx from Nintendo games [Pikmin, Luigi's Mansion]
  - .sam+pps [Lost Kingdoms 2 (GC)]
  - Rockstar San Diego (2003-2004) - AXHD
  - .wave: simple CWAV container [Cursed Castilla (3DS)]
  - GSW+SND / VBC+SND: sound banks [Spiderman (GC/PS2)]
  - SE00 Mushihimesama sfx
- various containers, can handled with TXTH
  - RayForce (Android) .asn: .mp3/.ogg container (loop list in the exe/so, in bytes)
- FSHB/.fsb: XBOX-IMA music? [Wallace & Gromit In Project Zoo (XBOX/PC)]
- KDJW/.kma: ?-IMA ADPCM music [Onigiri Online (PC)]
- many formats supported by GARbro
  - https://github.com/morkt/GARbro
- formats supported by foo_adpcm (most are very obscure so not generally useful)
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
- Key .ovk ogg container for voices
  * https://github.com/liclac/LBTools
  * container, not really audio
- .snd extra data+FSB [Climax games: Rocket Knight (PS3), Shattered Memories (PS2)]
- Blitz Games sfx mini PS-ADPCM or GC-ADPCM.
- Samurai Shodown Anthology: adpcm + inf GCADPCM
- Project_IGI .wav with ILSF interleaved DVI IMA
- AI War Fleet Command music 128000hz?
- imuse: add chunk subsongs
- Monster House PS2 

## ignored improvements
(for fun but not really useful)

- TXTP inline segments/layers (for mini/virtual txth)
  - `file > file`: segments
  - `file : file`: layers
  - multichars for windows support?
  - virtual txtp are limited so not really useful (maybe for CLI)
- TXTP: some kind of remap ea that would change FL FC FR BL BR LFE to standard FL FR FC LFE BL BR
- TXTH/TXTP: force internal name?
  - ever useful?
- TXTH: add xor mode/key? (IQ Remix)
  - often pre-decrypted


# CLEANUP

## general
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
- global: remove stack_alloc.h in the future 
  - kept around in case it's useful for quick C99 > c89 fixes?
- decoder: use AICA step rather than index

## decoders
- sample buffer: structure
  - should support pcm16 and float (MPEG, XMA, etc)
  - manages copying to/from other buffers
  - give pointer to external plugins, so improve copying
  - also use "sample_t" instead of "sample" (subtle shadowing bugs)
- blocked: add frame_t / packet_t to read block sizes better
- blocked: add sub-interleave and remove _int decoders


## meta cleanup
- remove .pos for ogg (fake format, use TXTP)
  - clean sli/sfl, clean baf
- remove G1L? (too simple, use bms)
- remove .brstmspm
- wmus > fake ext?
- move adx key detection code to adx_keys.c
- MIH cleanup
- rename raw metas to `raw_xxxxx` (`init_vgmstream_pc_al2`)
- init_vgmstream_ngc_str move to dsp meta

## txth
- TXTH possible changes
  - change the parser so all parameters are calculated at the end so it acts more like a config and less like a script
  - change sample_type to an inline solution (num_samples = 0x1000 bytes? 0B1000?)
  - remove unused codecs? (coding_PCM8_U_int? IMA4?)
  - remove unused codec modes? (atrac3 joint stereo?, dsp byte interleave?)
- TXTH: new old codecs 
  - siren14 for .s14?
  - .sc EXAKT SASSC 8-bit DPCM [PS2] 
- TXTH: chunk_skip to skip N bytes at start/end
- TXTH: dsp coefs read immediate like other formats instead of using last header_file
- TXTH: loop threshold, loop samples max
- TXTH: first interleave (mojipittan ps2 first block)
- TXTH: math inside offsets @(0x10 + 0x04)
- TXTH: dechunking with variable size
- TXTH: hist for IMA (needed?)
- TXTH: read num_samples with subfiles: problem, subfile is opened at end
- maybe auto detect xma1 encoder delay
- encoder delay in mp3
- add name_offset to the name table?
- better security when including files (name list only in dir), make comment?
- improve .h imports, pimpl idiom, interdeps
- txth math: Recursive Descent Parsing / shunting-yard calculator in c
  - operate with unary/binary functions, with @ being one (makes "@(4 + 4)" possible)
- txth option to swap l+r, saturn PCM goes right first


## txtp
- TXTP: alt time modes? bmp = N, time 10B = beats (for Wwise)
- TXTP: overlapped transitions
  * "playlist" layout?
  * Smash Hit uses overlapped segments
  * paper mario loop layers different points
    https://hcs64.com/mboard/forum.php?showthread=63084
- TXTP: set time final exact for easier calculations
- TXTP: refcounted streamfile for massive opens
- TXTP/etc cleanup: array_grow(**ptr, etc)
- TXTP: configure layer layout max manually (so catch errors better in other metas)
  - not easy since buffer depends on max channels (remove/rename)
  - should be fixed in playlist layout
  

## unsorted
- streamfile: remove bar streamfile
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
- streamfile buffer init not make bigger than filesize
- tags: foobar cache tagfile / improve speed
- get_blocked_samples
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


- ubsan: left shift UB **fixable: dsp psx dtk vadpcm xa asf circus(all) ubi-adpcm
  * test: procion, imuse, xmd, eaxa, EA_MT
- ubsan: big shifts in compresswave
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
  - formats .py to generate .md with info
- tags: create RIFF with comment tags (ID3)
  - https://www.blisshq.com/music-library-management-blog/2016/02/16/music-players-support-wav-tags/#comment-2518539287
  - https://hydrogenaud.io/index.php/topic,88857.0.html
- upload test suite (cleanup needed)
- missing formats with names: GSB+GSP, XA30 (utf16)
- use DLL delayed loading configurable during compile (substitute functions)
- automate changelog?: https://github.com/ifcaro/Open-PS2-Loader
  - script that reads git from some commit to current?
- automatic/default channel mapping
- winamp: for $AUTOTRACK doesn't like TRACKNUMBER (more common) and wants TRACK
- add plugin proper logging
- codec: silence/dummy codec for Ubi SB/BAO / txth?
- better version numbering: commit new version when creating a release (date version?)
    - buggy r1020 version numbers (git --describe)
- universal seeking code that also skips looping and stuff
- mixing: output channels don't show if mixing not init?
- mixing: add repeating fade?
- loop list: name_list for ogg/fsb and few others than loop?
  - could also rename + use regular txth or force txth first somehow  
- calculate codec_bitrate for CBR codecs: 
  - maybe let codecs set frame_size (ex. NXOPUS)
  - get_frame_size can't be used since some VBR codecs report frame_size (ex. FFmpeg)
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
- companion files for bank loaders like mpf
- _tgc raw parser move lower priority?
- ffmpeg crap
  - request_sample_fmt for opus float (in the codecCtx, before initializing the decoder)
  - add seek accurate flag for ogg? (loop)
- clean block layout multilayout crap:
  - add block layout
  - on setup vgmstream move layout to sublayout
- crosstrack/crosslayer can be optimized with padding
- compilers: try -fcatch-undefined-behavior in clang
- logger can't write long lines
- check about /O n in cmakes
- vrts.py
- ifdef and implementation ttps://github.com/lieff/minimp3/issues/17
- optimizations: don't preload loop config in init vgmstream but after reading vgmstream and doing setup_vgmstream?
  * allows setting 0/1 outsize loop function

- multifile
  - Symphonic Rain opens 99 total files (though all come from a pack)
    * open-close when file isn't being used?
    * since devs are probably loading everything in memory I could do just that too
  - check ZOE2 txtp multibank files
  - tags.m3u multiline comments (detect "\n" and change to "\r\n" or " \n"?)
  - fix multisegments with many os files
    * reuse externally: hacky
    * reopen sf: 
