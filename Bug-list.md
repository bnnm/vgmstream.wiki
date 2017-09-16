# KNOWN BUGS / DEFECTS / OTHERS #

**general**
- vgmstream doesn't (can't) reproduce in-game music 1:1 (internal resampling, filters, volume, etc, are not replicated)
- some formats loop_end may be 1 sample off, depending if loop end means "loop after playing this sample" or "loop when reaching this sample" (ex. some files suspiciously use "loop_end=123455, num_samples=123456")
- ADPCM variants (ex. DSP, IMA, PS-ADPCM) may need to preserve history when looping (hard to test)
- formats with internal STREAMFILEs (ex. AIX) don't like vgmstream_open_stream opening FILE per channel (never used in practice)
- coding_utils: ffmpeg_make_riff don't always crete proper RIFF headers (ok for now but may break if FFmpeg changes stuff)
- coding_utils: ms_audio_get_samples doesn't give exact XMA total/skip samples vs xmaencode (to be researched)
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
- mpg123: DLL could be updated (would fix rare MP3 in GENH, not needed by others)
  * works fine, but official Win builds seem to be incorrectly compiled with MingW dependencies

**cleanup**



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
- all: file handles not correctly closed in some cases (ex. OGG+SLI)
- foobar: possible seeking problems with loop disabled
- foobar: cannot play files with many channels (+8?)
  * "Unrecoverable playback error: Invalid audio stream specifications"
- audacious: some compiler warnings could be improved
- test.exe: files with unicode names don't work in Windows CMD (messy to do and preserve multiplatform code)
- test.exe: name is dumb and error-prone

***

**meta**
- XWB: compact mode not tested
- XWB XMA: XACT v35/36/37/39 not tested
- XWB MSADPCM: XACT2 looping not tested
- XWB WMAv1: not tested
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
- MS-IMA variants: should write header sample + skip last sample in block (at least MS/XBOX IMA, like MSADPCM)
- Wwise-IMA: may use a slightly different rounding model
  * https://forum.xentax.com/viewtopic.php?p=117959#p117959
- FSB4/5 MPEG: inconsistently positioned garbage at the beginning of some files
- XBOX IMA: segfault with certain multichannel configs
- OGL Vorbis: num_samples in non-looping files is a bit off (approx calcs)
- FSB5 PCM24/PCM32/VAG/XWMA: not implemented (no known games)
- MPDS (short): unknown coef format [T3 Redemption, MI: Operation Surma (GC)]
- Wwise Vorbis: unsupported existing variants: old 0x2C, 0x32; new 0x2a (examples needed)
- Wwise: "adtl" loop info not parsed (never seen)
- FSB4, VAG, Wwise: sfx or some tracks may loop when they shouldn't due to how loop detection works
- MSF MPEG: strange-sounding bgm_001.msf found in Caladrius Blaze
- AKB2 OGG: strange num_samples value
- AKB2: multistream support could be improved [sfx]
- SCD: unneeded MPEG sample rate fix? [Kingdom Hearts HD, Drakengard 3]
- VAWX: inaccurate ATRAC3 total samples
- SCD: skipping the "MARK" chunk may be buggy with OGGs [FFXIV]
- VAG: decoding and total samples slightly off in interleaved with double header files [Jak X]
  * "first short block" needed
- Unity audio: to be researched
- Unreal Engine SoundWaveNode: to be researched
- Xanadu NEXT RIFF: to be researched
  * https://patchwork.ffmpeg.org/patch/3425/
- Titanfall 2 MSTR: to be researched
  * http://forum.xentax.com/viewtopic.php?f=17&t=15408&p=127412
- XWMA: num_samples vary from slightly to massively off
- XNB: to be researched (PCM, MSADPCM, XMA?) [Xna games]
- .forge CommonBAO files: to be researched [Assassin's Creed, Prince of Persia 2008]
  * variable length fields of unknown format
  * codecs: XMA (X360), OGG (PC), IMA?, PCM?
- Metal Gear Solid HD collection music files: not enough files to implement
  * short variations of MSF and XWMA
- Sony PS2 XVAB (.xv), XSEH (.voi, .v, .se) [Sony framework SFXs, like RXWS]
- SABJ/.sab: ATRAC9, to be researched [Dragon Quest Builders (PSV)]
- RWS: no PCM16LE (samples needed), no loop support, multistream support could be improved
- EA SCxx: 
  * missing N64 ADPCM (not needed? DSP predecessor, with file coefs?)
  * missing ATRAC3plus
  * missing EA MicroTalk w/ PCM blocks [early PS2 games]
  * some files could loop with .MAP companion files (to be tested)
- EA new format: XAS/EALAYER3/EAXMA/PCM
  * SNS (headerless): Boogie SuperStar, 2010 FIFA World Cup South Africa
  * SBS+SBR: Fifa 11 (X360), NBA Jam (Wii), 
  * ?: FIFA 12, NBA 10, NBA Elite 11, Medal of Honor (5ch), Dragon Age Inquisition, Burnout Paradise, Sims 3, Battleforge, Red Alert 3
  * towav.exe (SNU)
  * sbs_extractor: https://github.com/ToadKing/sbs_extractor
  * https://www.hcs64.com/mboard/forum.php?showthread=25386&showpage=0
  * http://forum.xentax.com/viewtopic.php?f=21&t=6233
  * https://zenhax.com/viewtopic.php?f=6&t=2496&view=next
  * http://forum.xentax.com/viewtopic.php?f=17&t=4922&start=75
- Charinko Hero itl: to be researched
- Star Ocean anamnesis: tri-Ace AAC OGG (examples needed)
- WAA/WAC/WAD/WAM: missing PS3/Wii variations
- Korogashi Puzzle Katamari Damacy: missing frame variations (headerless)
- STRM in Cursed Castilla 3DS: unsupported AAC (needs to find num_samples manually)
- The Great Escape *.PSF (Xbox/PC): possibly PS-ADPCM variation
- XWB: could try to get names from the XWB first
- Fahrenheit IMA: https://github.com/rutsky/fahrenheit_music_extraction

***

**unsupported/buggy codecs**
- XMA: gapless/looping is slightly off due to some issues
  * loop values are relative to encoder delay, which is currently not read/set
  * FFmpeg doesn't decode some samples/subframes in the last frame
  * total samples aren't properly calculated (XMA1 is off and XMA2 header value is incorrect with some sample rates)
  * all these make gapless songs and edge looping incorrect [Halo ODST, Tales of Vesperia]
- XMA: unsupported true multichannel [Devil May Cry 4, Marvel Ultimate Alliance]
  * must be fixed in FFmpeg
- HCA: rare .hca incorrectly filtered vs hcadecoder
- BNSF: some frames incorrectly decoded (bug in libsiren vs reference implementation)
- BNSF type 2: unknown Siren14 variant [Tales of Zestiria sfx, idolmaster iOS]
- ATRAC9 (RIFF, FSB5, Wwise, XVAG, RAKI, SXD): no proper decoder
- tri-ace Mobile AAC: unknown ADPCM [Heaven x Inferno, Star Ocean Anamnesis]
  * https://hcs64.com/mboard/forum.php?showthread=49496
- VAWX: unsupported "blocked" 6ch files [No More Heroes PS3]
- EA-XMA: unsupported "blocked"+interleave XMA variant [Battlefield 1932, Dante's Inferno, Tiger Woods PGA Tour 06]
  * needs EA_XMA_STREAMFILE for FFmpeg
  * ea_multi_xma: https://hcs64.com/files/ea_multi_xma02.zip
  * http://forum.xentax.com/viewtopic.php?p=35446#p35446
- FSB5 FADPCM: unknown ADPCM [Forza Motorsport sfx]
- FSB4/5 CELT: to be researched [The Witcher 2 (PC), Styx: Master of Shadows]
- XMD: unknown ADPCM [Silent Hill 4 (Xbox)]
  * decoder EXE exists
  * starts at 0x0c
  * frames of 0x0d: 2 hist samples + 9*2 nibbles in mono, probably double in stereo 
  * writes 2 hist, decodes into 16 samples, ignores last 2 bytes (4 nibbles)
- XMD: unknown ADPCM [Castlevania - Curse of Darkness (Xbox)]
- XVAG type 7: unknown PS ADPCM variant [inFamous PS3]
- PCFX ADPCM: OKI ADPCM variant, needs new decoder + GENH (PCFX files are headerless)
  * mednafen, ffmpeg, foo_adpcm
- OKI ADPCM: unsupported games [Circus-XPCM, Konami-Gungage, KID-WAF]
  * foo_okiadpcm: https://gitlab.kode54.net/kode54/foo_adpcm/blob/master/foo_oki/foo_okiadpcm.cpp
- DERP/.adp: unknown codec ("ffmpeg pcm_zork codec at 11025"?) [Stupid Invaders PC]
- NXAP/.adp: unknown ADPCM [Time Crisis 4 PS3]
- ASF from Croc 2 PC: unknown ADPCM
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=6807
- ESS: unsupported Eugen Systems' games [RUSE, Wargame, Act of Aggression]
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=15423
- Codemasters ADPCM: unsupported [DIRT, GRID]
  * decoder: http://forum.xentax.com/viewtopic.php?f=10&t=13681
- Ubi ADPCM: unsupported ADPCM [Far Cry 2, various Splinter Cell]
  * DecUbiSnd: https://bitbucket.org/Zenchreal/decubisnd/downloads/
- Evolution engine sound [Warframe, Darkness II, Star Trek, Dark Sector]
  * http://forum.xentax.com/viewtopic.php?f=17&t=13701
- Fahrenheit/Indigo Prophecy ADPCM: unknown IMA variant
- Xbox IMA stereo interleave: multichannel 2ch + 2ch + ..., each 2ch interleaved [Shellshock NAM 67 Xbox]
- ADX: EOF packet/footer not parsed, possibly not needed as vgmstream uses exact sample to stop
 * https://hcs64.com/mboard/forum.php?showthread=8687&showpage=116#post_50114
- ADX: key parsing could be improved (type8 keywords and type9 16b keys) [ADX デコダー 1.31]
- ATRAC3: FFmpeg's decoding is a bit off, specially the first samples and with complex waveforms
- FFT A2 IMA: sounds ok but has wrong waveform
- MED: Missing IMA 3-bit ADPCM
- HWAS: IMA variation? (silence deviates)
 * ex. Tony Hawk's Downhill Jam: 01 BGM #01 [MAIN.GOB].hwas
- MX vs ATV - Unleashed (PC): unknown ADPCM
- EA N64 ADPCM (not needed? DSP predecessor, with file coefs?)
- EA MicroTalk w/ PCM blocks [early PS2 games]
- P3D MPEG: last interleaved block is smaller than interleave 0x400 (unsure how to split)
- Guitar Hero 2 last stream of half frame rate ignored in some files
- SNS/SNU doesn't loop correctly
- AWC: missing XMA variation
- reset_mpeg may need to work like flush_mpeg (to be tested)

***

**encryption**
- BGW type 3: unknown ATRAC3 encryption [Final Fantasy XI PC?]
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
- .pos support for all formats (must not collide with at3's .pos; adds an fopen)
  * for fixed formats only? (ex. XA for SotN)
  * in pos meta only?
- select stream number (~ STREAMFILE->stream_index = N) (interface to be defined)
- make vgmstream easier to compile as DLL (opaque structs, get_option(x))
- CLAMPSTREAM (formats within formats)
- EXESTREAM (external decoders)
- upload test suite (cleanup needed)
- AIMP plugin: https://github.com/lltcggie/vgmstream/tree/aimp
- CRI original adx keys rather than derived start/add/mult
- .fsbkey (needs a read callback to unXOR on the fly)
- add at3.pos (nonlooping files only; for falcom)
- remove MP4.c meta_FFmpeg
- init_vgmstream_pc_adp_bos divide in two files
- coding_EACS_IMA rename to EA_IMA
- remove get_high_nibble from XA
- rename ps2_vag (psp, vita), ps3_sgxd (psp)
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

