# KNOWN BUGS / DEFECTS / OTHERS #

**general**
- vgmstream doesn't (can't) reproduce in-game music 1:1 (internal resampling, filters, volume, etc, are not replicated)
- some formats loop_end may be 1 sample off, depending if loop end means "loop after playing this sample" or "loop when reaching this sample" (ex. some files suspiciously use "loop_end=123455, num_samples=123456")
- ADPCM variants (ex. DSP, IMA, PS-ADPCM) may need to preserve history when looping (hard to test)
- formats with internal STREAMFILEs (ex. AIX) don't like vgmstream_open_stream opening FILE per channel (never used in practice)
- coding_utils: ffmpeg_make_riff don't always crete proper RIFF headers (ok for now but may break if FFmpeg changes stuff)
- dual extensions (ex. ".akb.bytes", ".cdk.wav") not supported
- encoder delay to be researched/fixed:
  * XMA (see below)
  * ATRAC3: GSB+GSP, RXWS, tri-Ace AAC, VAWX, XWB
  * MPEG: SCD, FSB, XVAG, MSF
- average bitrate is borked for some newer codecs
- code: general unsafe funcs/buffer overflows, segfaults/infinite loops with invalid data
- code: clHCA.c warnings could be improved
- code: warning with disabled external libs could be improved (but would result in uglier code)
- code: performance could be improved overall (but it's fast enough and simpler code is preferable in most cases)
- Gamecube games (unlike Wii) sample rate should be slightly higher due to a hardware bug
  * https://dolphin-emu.org/blog/2017/11/03/dolphin-progress-report-october-2017/
  * https://github.com/dolphin-emu/dolphin/pull/6040
  * can be hard to detect when it's Wii or GC
  * not all games are coded expecting this
- PSX loop detector: may start incorrectly at +-28
- some components/layout are kinda strange and non-standard: AIX/AAX, OGG, SCDINT, etc

***

**components**
- builds: version.mk/version.h could be simplified
- builds: cleanup, Linux builds, don't depend on MinGW, move PHONYs
- make: ZIP target should include licenses (problematic Win support)
- xmplay: GCC linking can be improved (GCC complaints)
  * check openmpt
- xmplay: no config dialog
- xmplay: extension list bigger than ~1000 crashes the options panel (~v3.8.2.17)
- xmplay: can't use subsongs
- winamp: adding to playlist doesn't check loop flag, total time is wrong until file is played
- winamp: unicode build problems with UNICODE Windows flag (MSVC default)
- foobar: possible seeking problems with loop disabled
- foobar: cannot play files with many channels (+8?)
  * "Unrecoverable playback error: Invalid audio stream specifications"
- foobar: info sometimes writes weird stuff "Bink > Binsamplerate" or "Xbox Med", stream index weird, etc
- audacious: some compiler warnings could be improved
- test.exe: files with unicode names don't work in Windows CMD (messy to do and preserve multiplatform code)
- test.exe: name is dumb and error-prone

***

**meta**
- XWB: compact mode not tested
- XWB XMA: XACT v35/36/37/39 not tested
- XWB MSADPCM: XACT2 looping not tested
- XWB WMAv3: not tested
- PS-ADPCM/XA: not fully accurate (implementations vary)
  * uses floats
  * may need to add 32 to the sample before shifting right (>>6) to improve rounding
  * VGMSTREAM: https://github.com/kode54/vgmstream/blob/master/src/coding/psx_decoder.c#L46
  * VB2RIP: https://github.com/Tatsh/cmdpack/blob/master/src/vb2rip.c#L148
  * PSP: https://github.com/hrydgard/ppsspp/blob/baf01ab99d7c89d536f6a4ee2f4ad0cd241eec11/Core/HW/SasAudio.cpp#L87
  * PS2: https://github.com/PCSX2/pcsx2/blob/master/plugins/spu2-x/src/Mixer.cpp#L80
  * filters?: https://gitlab.kode54.net/kode54/foo_psf/blob/master/PSXFilter.cpp
  * seems to be byte-exact vs EA's sx.exe (could be EA's variation)
- MS-IMA variants: should write header sample + skip last sample in block
  * at least MS/XBOX IMA, like MSADPCM, as per official MS spec
- Wwise-IMA: may use a slightly different rounding model
  * https://forum.xentax.com/viewtopic.php?p=117959#p117959
- XBOX IMA: segfault with certain multichannel configs
- OGL Vorbis: num_samples in non-looping files is a bit off (approx calcs)
- FSB5 PCM24/PCM32/VAG/XWMA: not implemented (no known games)
- MPDS (short): unknown coef format [T3 Redemption, MI: Operation Surma (GC)]
- Wwise Vorbis: unsupported existing variants: old 0x2C, 0x32; new 0x2a (examples needed)
- Wwise: "adtl" loop info not parsed (never seen)
- FSB4, VAG, Wwise, XWB: sfx or some tracks may loop when they shouldn't due to how loop detection works
- MSF MPEG: strange-sounding bgm_001.msf found in Caladrius Blaze
- AKB2 OGG: strange num_samples value
- AKB2: multistream support could be improved [sfx]
- SCD: unneeded MPEG sample rate fix? [Kingdom Hearts HD, Drakengard 3]
- VAWX: inaccurate ATRAC3 total samples
- VAG: decoding and total samples slightly off in interleaved with double header files [Jak X]
  * "first short block" needed
- Unity audio: to be researched
- XWMA: num_samples vary from slightly to massively off
  * currently it's parsed by FFmpeg which doesn't calc num_samples properly
- XNB: missing XMA [XNA games]
- Metal Gear Solid HD collection music files: not enough files to implement
  * short variations of MSF and XWMA
- Sony PS2 XVAB (.xv), XSEH (.voi, .v, .se) [Sony framework SFXs, like RXWS]
- SABJ/.sab: ATRAC9, to be researched [Dragon Quest Builders (PSV)]
- RWS: no PCM16LE (samples needed), no loop support, multistream support could be improved
- EA SCxx: 
  * missing N64 ADPCM (not needed? DSP predecessor, with file coefs?)
  * missing ATRAC3plus
  * some files could loop with .MAP companion files (to be tested)
- EA EAAudioCore formats (SNR+SNS, SPS, SNU)
  * EALayer3 discard modes are not 100% correct ATM (not very noticeable)
  * missing EASpeex (libspeex variant, for voices): common but probably not worth adding, there is a converter out there using EA's DLLs
  * missing EAOpus (Opus variant, for voices?): rare, could be added
  * missing EATrax (ATRAC9 variant): maybe...
  * missing other ids: not seen
- Star Ocean anamnesis: tri-Ace AAC OGG (examples needed)
- WAA/WAC/WAD/WAM: missing PS3/Wii variations
- STRM in Cursed Castilla 3DS: unsupported AAC
- The Great Escape *.PSF (Xbox/PC): possibly PS-ADPCM variation
- XWB: could try to get names from the XWB first
- Fahrenheit IMA: https://github.com/rutsky/fahrenheit_music_extraction
- .s14: missing _L+_R support (current code can't work with custom codecs)
- MUSC: clicks every new block
- non-standard IMA ADPCM (incorrect wave when decoding as IMA)
  * Final Fantasy Tactics A2 (DS) .STRM
  * Lego Racers (PC) .TUN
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
- Ubi MAP (.sm0..7): similar to Ubi BANK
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
- Heroes and Castles .caf ALAC
- Wayforward .wave 3DS: 
  * Adventure Time - Hey Ice King! Why'd You Steal Our Garbage
  * Mighty Switch Force!
  ? Centipede - Infestation
- Unknown 3DS .wave: Punch Club
- H4M / HVQM4
  * https://github.com/hcs64/vgm_ripping/tree/master/demux/h4m_audio_decode
  * https://wiki.multimedia.cx/index.php?title=H4M
  * http://www.interone.co.jp/interone_games25/killer7/killer7/Src/Matsu/hvqm4/
  * http://www.chaos.cs.tsukuba.ac.jp/research/index.html#2


***

**unsupported/buggy codecs**
- XMA: gapless/looping is slightly off due to some issues
  * FFmpeg doesn't decode the "setup"(?) subframe and last subframe
  * XMA2 total samples aren't properly calculated (header value doesn't apply start/end skips)
  * all these make gapless songs and edge looping incorrect [Halo ODST, Tales of Vesperia]
- HCA: rare 1.3 .hca incorrectly filtered vs hcadecoder
  * supported in [VGAudio](https://github.com/Thealexbarney/VGAudio)
- BNSF: decoding is not byte-exact vs [reference implementation](http://www.itu.int/rec/T-REC-G.722.1-200505-I/en)
- BNSF type 2: unknown Siren14 variant [Tales of Zestiria sfx, idolmaster iOS voices]
- ATRAC9 (RIFF, FSB5, Wwise, XVAG, RAKI, SXD): no proper decoder
- tri-ace Mobile AAC: unknown ADPCM [Heaven x Inferno, Star Ocean Anamnesis]
  * https://hcs64.com/mboard/forum.php?showthread=49496
- VAWX: unsupported "blocked" 6ch files [No More Heroes PS3]
- FSB5 FADPCM: unknown ADPCM [Forza Motorsport sfx, Dead Rising 4 PC]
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
- OKI ADPCM: unsupported games [Circus-XPCM, Konami-Gungage, KID-WAF]
  * foo_okiadpcm: https://gitlab.kode54.net/kode54/foo_adpcm/blob/master/foo_oki/foo_okiadpcm.cpp
- DERP/.adp: unknown codec ("ffmpeg pcm_zork codec at 11025"?) [Stupid Invaders PC]
- NXAP/.adp: unknown ADPCM [Time Crisis 4 PS3]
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
- EA N64 ADPCM (not needed? DSP predecessor, with file coefs?)
- P3D MPEG: last interleaved block is smaller than interleave 0x400 (unsure how to split)
- Guitar Hero 2 last stream of half frame rate ignored in some files
- AWC: missing XMA variation
- reset_mpeg may need to work like flush_mpeg (to be tested)
- Ogg streams from the .mediastream_s files in Watchmen: The End is Nigh
- Para Para Paradise 2nd Mix: vox ADPCM
  * https://hcs64.com/mboard/forum.php?showthread=25044&showpage=1
- ATRAC3 for EA SCHL [Medal of Honor Heroes 2 (PSP)]
- BINKA: bink audio [Titanfall 2, Scribblenauts DC]

***

**encryption**
- SCD v1: unknown XMA encryption [Final Fantasy XI X360]
  * https://hcs64.com/mboard/forum.php?showthread=48142
- raw S-E ATRAC3: unknown ATRAC3 encryption [Dirge of Cerberus]
  * https://hcs64.com/mboard/forum.php?showthread=49782
- AKBP: encrypted content? [Final Fantasy Agito (Mobile)]
- New Tokyo Legacy: encrypted Ogg?
- Rome 2 Total War: XORed WEMs
- new Wonder Boy .fish (blowfish?)
- Tales of Asteria
- Super Mario Run
- AWC: missing encrypted PC variation

***

**cleanup / new features**

- M3U playlist with tags: fake name "tag string %title% %etc%"
  * commands: $s=1,$i,$f,etc, accept whitespaces
  * special:%filename% %basename% %streamname%
  * xmplay: test flag to enable path handling
- automate foobar format register list [plugin code to be researched]
- mute selected channels for crossfading multichannel files (interface to be defined)
  * ex. Metal Gear Solid 3, Resonance of Fate, FFXII-2, Okami HD
  * channel split?
- configurable downmix (ex. for >8ch in foobar)
- .pos support for all formats (must not collide with at3's .pos; adds an fopen)
  * for fixed formats only? (ex. XA for SotN)
  * in pos meta only?
- API: make vgmstream easier to compile as DLL (opaque structs, get_option(x))
- CLAMPSTREAM (formats within formats)
- EXESTREAM (external decoders)
- upload test suite (cleanup needed)
- AIMP plugin: https://github.com/lltcggie/vgmstream/tree/aimp
- .fsbkey (needs a read callback to unXOR on the fly)
- add at3.pos (nonlooping files only; for falcom)
- remove MP4.c meta_FFmpeg
- remove get_high_nibble from XA
- rename ps2_vag (psp, vita)
- formats with names: BAF, GSB+GSP, RSD, XA30 (utf16)
- xmplay split  
  *  https://hydrogenaud.io/index.php/topic,110099.0.html
  *  https://hydrogenaud.io/index.php/topic,42720.0.html
  *  https://github.com/mudlord/xmplay/blob/master/xmp-gme/xmp-gme.cpp
  *  https://ssz.bitbucket.io/input_plugins.html#sid
- .vcfg file w/ tlv: name, offset/size,stream_num,channel bitmask,loop/loopmax, etc
- "small interleave detector" log
- util.c interleave_channel remove
- performance test with many fopen
- EA bank/stream force opening multiple buffers to improve speed
  * detect when multiple are not needed, instead?

