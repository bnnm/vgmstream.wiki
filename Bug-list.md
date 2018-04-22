# KNOWN BUGS / DEFECTS / OTHERS #

**general**
- some formats loop_end may be 1 sample off, depending if loop end means "loop after playing this sample" or "loop when reaching this sample" (ex. some files suspiciously use "loop_end=123455, num_samples=123456")
- ADPCM variants (ex. DSP, IMA, PS-ADPCM) may need to preserve history when looping (hard to test)
- coding_utils: ffmpeg_make_riff don't always create proper RIFF headers (ok for now but may break if FFmpeg changes stuff)
- dual extensions (ex. ".akb.bytes", ".cdk.wav") not supported
- encoder delay to be researched/fixed:
  * XMA (see below)
  * ATRAC3: GSB+GSP, RXWS, tri-Ace AAC, VAWX, XWB
  * MPEG: SCD, XVAG, MSF (probably not used)
  * ATRAC9: various
- average bitrate is borked for some codecs
- code: general unsafe funcs/buffer overflows, segfaults/infinite loops with invalid data (little incentive to fix)
- code: clHCA.c warnings could be improved
- code: warning with disabled external libs could be improved (but would result in uglier code)
- code: performance could be improved overall (but it's fast enough and simpler code is preferable in most cases)
- plugins: seek code slow (very complex to fix)
- Gamecube games (unlike Wii) sample rate should be slightly higher due to a hardware bug
  * https://dolphin-emu.org/blog/2017/11/03/dolphin-progress-report-october-2017/
  * https://github.com/dolphin-emu/dolphin/pull/6040
  * can be hard to impossible to detect when it's Wii or GC
  * not all games are coded expecting this (ex. Killer7 doesn't, some Sonic games do)
- PSX loop detector: may start incorrectly at +-28
- some components/layouts are kinda strange and non-standard: AIX, OGG, etc
- ATRAC9/FSB Vorbis/etc: looping uses discard seeking, slow
  * noticeable on slow system when loop start is well into the file, ex. The 25th Ward's SLV_11
  *  > use vorbis_packet_blocksize to get samples to skip
   https://kaworu.ch/blog/2013/09/29/writting-ogg-slash-vorbis-comment-in-c/

***

**components**
- builds: version.mk/version.h could be simplified
- make: ZIP target should include licenses (problematic Win support)
- xmplay: GCC linking can be improved (GCC complaints)
  * check openmpt
- xmplay: no config dialog
- xmplay: extension list bigger than ~1000 crashes the options panel (~v3.8.2.17)
- xmplay: can't use subsongs
- winamp: adding to playlist doesn't check loop flag, total time is wrong until file is played
- winamp: unicode build problems with UNICODE Windows flag (MSVC default)
- foobar: cannot play files with many channels (+8?)
  * "Unrecoverable playback error: Invalid audio stream specifications"
- foobar: info sometimes writes weird stuff "Bink > Binsamplerate" or "Xbox Med", stream index weird, etc
- audacious: some compiler warnings could be improved
- test.exe: files with unicode names don't work in Windows CMD (messy to fix and preserve multiplatform code)
- test.exe: name is dumb and error-prone

***

**meta**
- XWB XMA: XACT v35/36/37/39 not tested
- XWB MSADPCM: XACT2 looping not tested
- XWB WMAv3: not tested
- PS-ADPCM/XA: not fully accurate (implementations vary)
  * uses floats, but PS1/PS2 maybe don't?
  * may need to add 32 to the sample before shifting right (>>6) to improve rounding
  * seems to be byte-exact vs EA's sx.exe (could be EA's copying the code), and Sony's PC tools use floats too
  * VGMSTREAM: https://github.com/kode54/vgmstream/blob/master/src/coding/psx_decoder.c#L46
  * VB2RIP: https://github.com/Tatsh/cmdpack/blob/master/src/vb2rip.c#L148
  * PSP: https://github.com/hrydgard/ppsspp/blob/baf01ab99d7c89d536f6a4ee2f4ad0cd241eec11/Core/HW/SasAudio.cpp#L87
  * PS2: https://github.com/PCSX2/pcsx2/blob/master/plugins/spu2-x/src/Mixer.cpp#L80
  * filters?: https://gitlab.kode54.net/kode54/foo_psf/blob/master/PSXFilter.cpp
- OGL Vorbis: num_samples in non-looping files is a bit off (approx calcs)
- FSB5 PCM24/PCM32/VAG/XWMA: not implemented (no known games)
- MPDS (short): unknown coef format [T3 Redemption, MI: Operation Surma (GC)]
- Wwise Vorbis: unsupported existing variants: old 0x32; new 0x2a (examples needed)
- FSB4, VAG, Wwise, XWB: sfx or some tracks may loop when they shouldn't due to how loop detection works
- MSF MPEG: strange-sounding bgm_001.msf found in Caladrius Blaze
- VAWX: inaccurate ATRAC3 total samples
- VAG: decoding and total samples slightly off in interleaved with double header files [Jak X]
  * "first short block" needed
- XWMA: num_samples vary from slightly to massively off
  * currently it's parsed by FFmpeg which doesn't calc num_samples properly
- XNB: missing compression
- Metal Gear Solid HD collection music files: not enough files to implement
  * short variations of MSF and XWMA
- Sony PS2 XVAB (.xv), XSEH (.voi, .v, .se) [Sony framework SFXs, like RXWS]
- RWS: no loop support, multistream support could be improved (probably meant to be 6ch)
- EA SCxx: 
  * missing N64 ADPCM (VADPCM) (not needed? DSP predecessor, with file coefs?)
  * missing ATRAC3plus
  * some files could loop with .MAP companion files (to be tested)
- EA EAAudioCore formats (SNR+SNS, SPS, SNU)
  * EALayer3 discard modes are not 100% correct ATM (not very noticeable)
  * missing EASpeex (libspeex variant, for voices): common but probably not worth adding, there is a converter out there using EA's DLLs
  * missing EAOpus (Opus variant, for voices?): rare, could be added
  * missing other ids: not seen
- WAA/WAC/WAD/WAM: missing PS3/Wii variations
- STRM in Cursed Castilla 3DS: unsupported AAC
- The Great Escape *.PSF (Xbox/PC): possibly PS-ADPCM variation
- Fahrenheit IMA: https://github.com/rutsky/fahrenheit_music_extraction
- .s14: missing _L+_R support (current code can't work with custom codecs)
- MUSC: clicks every new block
- non-standard IMA ADPCM (incorrect wave when decoding as IMA)
  * Final Fantasy Tactics A2 (DS) .STRM
  * Lego Racers (PC) .TUN (needs alt IMA expand without +1)
- Ghostbusters SMP: PS3 (ATRAC3), Wii, PC (MSADPCM)
- RD03: wrong last shortblock
- Mario Golf 3DS looping bug (ex. song_1on1put.dspadpcm.bcstm) missing shortblock?
- AAC mode in txth + bytes to samples
  * AAC/ ADTS HEADER, ADIF header also exists
  * https://web.archive.org/web/20040706164616/http://www.audiocoding.com:80/wiki/index.php?page=ADTS
  * https://web.archive.org/web/20040406211517/http://www.audiocoding.com:80/wiki/index.php?page=ADIF
  * https://web.archive.org/web/20040706164616/http://www.audiocoding.com:80/wiki/index.php?page=program_config_element
  * https://wiki.multimedia.cx/index.php/Understanding_AAC
- Ubi BANK (.sb0..7): missing type 0x06 variation in Rainbow Six Vegas PSP
- Ubi MAP (.sm0..7): database format similar to Ubi BANK
  * base header, points to sections (ex. a level with all of its sounds and music)
    * 0x00: version
    * 0x04: section size
    * 0x08: entries
    * rest is padding inside size (can be blank, 0x0c, etc)> 
  *  for each entry: 0x30 (varies with version)
    * 0x00: unk (0=audio, 1=config?)
    * 0x04: null
    * 0x08: absolute offset to header
    * 0x0c: size of header
    * 0x10: name (null terminated and with garbage) (size 0x20)
  * section header ex 026BACA0 0000BA60
    * 0x00: null?
    * 0x04: section1 offset
    * 0x08: section1 num
    * 0x0c: section2 offset
    * 0x10: section2 num
    * 0x14: entries size?
    * 0x18: section3 entries?
    * 0x18: section3 size?
    * 0x1c: extra section offset
    * 0x20: extra section size
  * subsection1, ex size 0x40 (varies with version)
  * subsection2, ex size 0x68, similar to sbx header portion
  * Example version/games
    * 00000003: Disney's Donald Duck - Goin' Quackers (GC) [2000]
    * 00000003: Batman - Vengeance (GC) [2001]
    * 00000003: Batman - Vengeance (PS2) [2001]
    * 00000003: Disney's Tarzan - Untamed (GC) [2001]
    * 00000007: Tom Clancy's Splinter Cell (PS2) [2002]
    * 000A0002: Batman - Rise of Sin Tzu (GC) [2003]
    * 0012000C: Tom Clancy's Splinter Cell Essentials (PSP) [2006]
    * 0012000C: Beowulf (PSP) [2007]
    * 00130001: Tom Clancy's Splinter Cell 3D (3DS)
    * 00180003: Open Season (PS2) [2006]
    * 00180003: Open Season (PSP)
    * 00180007: Star Wars Lethal Alliance (PSP) [2006]
    * 00190001: TMNT (PSP) [2007]
    * 00190005: Surfs Up (PSP)
    * 001D0000: Michael Jackson - The Experience (PSP)
    * 001D0000: Tom Clancy's Splinter Cell HD (PS3)
    * 001D0000: Tom Clancy's Splinter Cell Chaos Theory HD (PS3)
    * 001D0000: Tom Clancy's Splinter Cell Pandora Tomorrow HD (PS3)
- Ubi BAO: evolution of BANK/MAP (similar concepts, still DARE engine), currently used by most games
  * resource = BAO = binary audio object? (from debug strings seems to mean this)
  * resource first byte = type 0x01 (header) or 0x02 (data)
    * 0x01: has table of variable size and possibly info in coded format
     * @0x01: version+subversion (also in type 0x02)
     * @0x04: table size, @0x08: file size-0x10, then config / hash / unknown values
     * @0x40: id(like in BANKs; used as references below) + size (0x04+0x04) table
    * 0x02: 0x28 subheader size, hash, and type/flags in 0x20, 0x24 = 0x02 always. Types:
      * 0x70: N PCM samples?
      * 0x50: unknown optional variable bytes (tables, coded header?) + stream, 
      * 0x40: project description?
      * 0x30: stream (header elsewhere)
      * 0x20: stream header (type, channels, ?, sample rate, ?, num samples, size, others?) + id info table?
      * 0x10: description table? (references ids from resource 0x01's table), may have external name table
  * order of type 0x02 isn't fixed but the above is common
  * stream data: ATRAC3 (PSP/PS3), VAG (PSP), OGG (PC), XMA2 (X360), IMA ADPCM (PC), PCM (PC), Ubi ADPCM?, 
  * data can be internal internal external (with stream name)
  * .pk/lpk/bao = ram package, spk/lspk/sbao = stream package
    * streams only seem to contain resource 0x01 (sometimes) and resource 0x02 type 0x50, but aren't different otherwise
  * Assassin's Creed 1 uses a slightly different version where resource 0x01 works much like resource 0x02 (size 0x28, flags)
- VXN: segments could be played in the same stream instead of subsongs (formats needs to be figured out)
- FF11: movies using PSX_configurable, unknown layout (TXTH/GENH)
- H4M / HVQM4
  * https://github.com/hcs64/vgm_ripping/tree/master/demux/h4m_audio_decode
  * https://wiki.multimedia.cx/index.php?title=H4M
  * http://www.interone.co.jp/interone_games25/killer7/killer7/Src/Matsu/hvqm4/
  * http://www.chaos.cs.tsukuba.ac.jp/research/index.html#2
- NekoBuro - Cats Block 3DS/Vita, Polara Vita: unknown bank format
- FSHB/.fsb: XBOX-IMA music? [Wallace & Gromit In Project Zoo (XBOX/PC)]
- KDJW/.kma: ?-IMA ADPCM music [Onigiri Online (PC)]
- .sch/PSF: custom PSX ADPCM with segmented minifiles? [The Great Escape (PC/PS2/Xbox)]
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
- Dead Rising (PC): missing looping
- .stz+.idx: unknown index format [Sylpheed (PS2)]
- PSQ+INT: subsongs + ? codec [State of Emergency (PS2), Evil Dead - A Fistful of Boomstick (PS2)]
- GSW+SND / VBC+SND: sound banks [Spiderman (GC/PS2)]
- VS: Unlimited Saga voices
- SE00 Mushihimesama sfx
- sbb+bkr: subsong format [P.N.03 (GC), Viewtiful Joe (GC), Resident Evil 4 (GC)]
 * interleave may change between games, no flag? (VJ: 4000, PN03: 2000)
- formats supported by foo_adpcm
  * OKI-ADPCM / Circus-XPCM sample files (*.PCM),
  * Konami-Gungage-XA sample files (*.8) [raw dataheader is in other files]
  * BasiL-WPD sample files (*.WPD)
  * TamaSoft-MPF sample files (*.MPF)
  * StudioMiris-WDT sample files (*.WDT)
  * Hayashigumi-KWF sample files (*.KWF)
  * jANIS-PX sample files (*.PX)
  * CLOVER-BW sample files (*.BW))
  * RAC IMA-ADPCM files from Star Trek: The Next Generation - A Final Unity PC game
- formats supported by towav 
  * 25 to Life (PC) .EMT (Ogg)
  * Crime Life: Gang Wars (PC) *.CMP
  * Emperor: Battle for Dune (PC) *.BAG
  * Eragon (PC) *.SEG
  * Forgotten Realms: Demon Stone (PC) *.SEG
  * Full Spectrum Warrior (PC) *.SND
  * Hitman: Blood Money (PC/PS2) *.STR
  * Just Cause (PC) *.SAB
  * King Arthur (PS2) *.MUS
  * Made Man (PC) *.WWB
  * Marvel: Ultimate Alliance (PC) *.ZSM/*.ZSS
  * MX vs ATV Unleashed (PC), *.WAV
  * Nox (PC, ???????? ?? ????? "audio.idx")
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
- San Andreas playlist format?
- kma files in Warriors: Legends of Troy?
- Climax SND subfiles [Rocket Knight (PS3), SH Shattered Memories (PS2)]
- at3 falcom psp games: loop in external text file
- Key .ovk ogg sounds
- Wizdom 3DS renamed .bcwav to .zic
- RayForce (Android) .asn: .mp3/.ogg container (loop list in the exe/so, in bytes)

***

**unsupported/buggy codecs**
- XMA: gapless/looping is slightly off due to some issues
  * FFmpeg doesn't decode the "setup"(?) subframe and last subframe
  * XMA2 total samples aren't properly calculated (header value doesn't apply start/end skips)
  * all these make gapless songs and edge looping incorrect [Halo ODST, Tales of Vesperia]
- HCA: rare 1.1 .hca incorrectly filtered vs hcadecoder
  * supported in [VGAudio](https://github.com/Thealexbarney/VGAudio)
- HCA decoding and loops/samples/skip not accurate
- BNSF: decoding is not byte-exact vs [reference implementation](http://www.itu.int/rec/T-REC-G.722.1-200505-I/en)
  * apparently audible, sounds worse
  * swap with this accurate DLL (slower): https://mega.nz/#!SU5S1aZY!Nmb3xUJvwOQfpPQw1C5sxM2nWYnByS86PRqFXICKacU
- BNSF type 2: unknown Siren14 variant [Tales of Zestiria sfx, idolmaster iOS voices]
- tri-ace PS2 music [Star Ocean 3, Valkyrie Profile 2]
  * streamed songs named .pk3 by the extractor (also some .020, unlooped)
  * may be compressed ADPCM (Yamaha ADPCM?) decompressed on the fly, or some custom MDCT
  * https://pastebin.com/Zcv5XfjV
- FSB4/5 CELT: to be researched [The Witcher 2 (PC), Styx: Master of Shadows]
  * libcelt version 0.6.1/0.7?
  * FFmpeg can use 0.1.0 Ogg CELTs, if compiled w/ libcelt
- XMD: unknown ADPCM [Silent Hill 4 (Xbox)]
  * decoder EXE exists
  * starts at 0x0c
  * frames of 0x0d: 2 hist samples + 9*2 nibbles in mono, probably double in stereo 
  * writes 2 hist, decodes into 16 samples, ignores last 2 bytes (4 nibbles)
  * possibly a variation of MSADPCM (checking decoder exe libs)
- XMD: unknown ADPCM [Castlevania - Curse of Darkness (Xbox)]
- XVAG type 7: unknown PS ADPCM variant [inFamous PS3]
- PCFX ADPCM: OKI ADPCM variant, needs new decoder + GENH (PCFX files are headerless)
  * mednafen, ffmpeg, foo_adpcm
- OKI ADPCM: unsupported games
  * foo_okiadpcm: https://gitlab.kode54.net/kode54/foo_adpcm/blob/master/foo_oki/foo_okiadpcm.cpp
- DERP/.adp: unknown codec ("ffmpeg pcm_zork codec at 11025"?) [Stupid Invaders PC]
- NXAP/.adp: Yamaha ADPCM variation, must be fixed [Time Crisis 4 PS3]
  * also missing looping
- ASF from Croc 2/Aladdin Nasira's Revenge PC: Argonaut ADPCM
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=6807
- ESS: unsupported Eugen Systems' games [RUSE, Wargame, Act of Aggression]
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=15423
- Codemasters ADPCM: unsupported [DIRT, GRID]
  * decoder: http://forum.xentax.com/viewtopic.php?f=10&t=13681
- Ubi ADPCM: some versions unsupported
  * DecUbiSnd: https://bitbucket.org/Zenchreal/decubisnd/downloads/
- Evolution engine sound [Warframe, Darkness II, Star Trek, Dark Sector]
  * http://forum.xentax.com/viewtopic.php?f=17&t=13701
- Fahrenheit/Indigo Prophecy ADPCM: unknown IMA variant
- Xbox IMA stereo interleave: multichannel 2ch + 2ch + ..., each 2ch interleaved [Shellshock NAM 67 Xbox]
- ADX: EOF packet/footer not parsed, possibly not needed as vgmstream uses exact sample to stop
 * https://hcs64.com/mboard/forum.php?showthread=8687&showpage=116#post_50114
- ADX: key parsing could be improved (type8 keywords and type9 16b keys) [ADX デコダー 1.31]
- ATRAC3: FFmpeg's decoding is a bit off, specially the first samples and with complex waveforms
- MED: Missing IMA 3-bit ADPCM
- Guitar Hero 2 last stream of half frame rate ignored in some files
- reset_mpeg may need to work like flush_mpeg (to be tested)
- Ogg streams from the .mediastream_s files in Watchmen: The End is Nigh
- Para Para Paradise 2nd Mix: vox ADPCM
  * https://hcs64.com/mboard/forum.php?showthread=25044&showpage=1
- ATRAC3 for EA SCHL [Medal of Honor Heroes 2 (PSP)]
- BINKA: bink audio [Titanfall 2, Scribblenauts DC]
- tri-ace AAC + Yamaha ADPCM: decoding slightly noisy
- .SPSD decoding a bit incorrect in some files, missing looping
- Ubi LyN MPEG: some files decode silence in one channel of the last block (extraction defect?)
- Various: missing validations, ex. FSB5 Vorbis doesn't check buff size on read
- Lego TUN: like UBI but don't +1 on expand nibble

***

**encryption**
- SCD v1: unknown XMA encryption [Final Fantasy XI X360]
  * https://hcs64.com/mboard/forum.php?showthread=48142
- AKBP: encrypted content? [Final Fantasy Agito (Mobile)]
- New Tokyo Legacy: encrypted Ogg?
- Rome 2 Total War: XORed WEMs
- new Wonder Boy .fish (blowfish?)
- Tales of Asteria
- Super Mario Run
- AWC: missing encrypted PC variation
- .rpgmvm: RPG Maker MV files M4A (iOS/Android?), XOR'ed with 0x10 key in System.json

***

**cleanup / new features**

- M3U playlist with tags: fake name "tag string %title% %etc%"
  * commands: $s=1,$i,$f,etc, accept whitespaces
  * special:%filename% %basename% %streamname%
  * xmplay: test flag to enable path handling (config: NoScanList=1)
  * when playing track plugins could read nearby .m3u and find tags
    * must find/handle subsongs correctly
  * load in test.exe, create RIFF with comment tags 
    * https://www.blisshq.com/music-library-management-blog/2016/02/16/music-players-support-wav-tags/#comment-2518539287
    * https://hydrogenaud.io/index.php/topic,88857.0.html
- configurable downmix (ex. for >8ch in foobar)
- API: make vgmstream easier to compile as DLL (opaque structs, get_option(x))
- EXESTREAM (external decoders)
- upload test suite (cleanup needed)
- AIMP plugin: https://github.com/lltcggie/vgmstream/tree/aimp
- formats with names: BAF, GSB+GSP, RSD, XA30 (utf16)
- xmplay split  
  *  https://hydrogenaud.io/index.php/topic,110099.0.html
  *  https://hydrogenaud.io/index.php/topic,42720.0.html
  *  https://github.com/mudlord/xmplay/blob/master/xmp-gme/xmp-gme.cpp
  *  https://ssz.bitbucket.io/input_plugins.html#sid
- EA bank/stream/etc force opening multiple buffers to improve speed
  * detect when multiple are not needed, instead?
- global: vgmstream should internally use "sample_t" instead of "sample" (subtle shadowing bugs)
- global: remove VARDECL and use more standard features (used in bfstm and g719_decoder)
- blocked: add sub-interleave and remove _int decoder
- streamfile: simplify setup for custom streamfiles
- streamfile: remove bar streamfile
- streamfile: fake header streamfile
- bug: test encoder delay in ATRAC9
- bug: ea blocked sps maybe stop at last block (to avoid concat files)
- bug: layered + FFmpeg writes encoding "FFmpeg"
- libacm: Update + add mono voices
- fix: ffmpeg init seek:adpcm_ea, ffmpeg av_codec_set_pkt_timebase deprecated
- clean: psx adpcm, badflags
- clean: ea_schl use block_update to get num_samples
- clean: use AICA step rather than index
- global: frame_size for psx-cfg, adx, ms-ima, msadpcm, mtaf
- global: MSADPCM interleaved, use GENH interleaved MSADPCM
- clean: proper MTAF block
- codec: port hca
- interleave: infinite recursion bug (some interleaved codecs + 0x00 + 1ch)
- aix: rename, free/etc layout in their own file
- fix/simplify layout decision in GENH
- plugin: disable/enable extensions
  * rather than vgmstream disabling accepted extensions (ex. ".wav") plugins should ignore those in a blacklist
- fix: dsp_bytes_to_samples, DSP frames can end before 0x08?
- ogg_vorbis clean calls/usage/init/ogg_vorbis_streamfile
- remove: .ace (zip format)
- clean MP3 decoder (use next block offset and consume)
- reverse .txth: set "file" to play (can be used for raw data + subsongs)
  * ex Castlevania Chronicles, Mojipittan > data_size must be specified
- linux audacious/test build may not work correctly

