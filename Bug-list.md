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
  * EA MPEG: may remove ~480 samples at the beginning (important for segmented files, ex. Harry Potter PS2)
- average bitrate is borked for some metas with subsongs
  - segments + layers have incorrect bitrate (EAXMA loop)
- code: generally unsafe/brittle (little incentive to test/fix)
  * segfaults/div by zero on bad headers
  * str functions not correctly used
  * buffer overflows (buf reads reads not testing buf size)
  * infinite loops with invalid data (layout stuff)
- code: warning with disabled external libs could be improved (but would result in uglier code)
- code: performance could be improved overall (but it's fast enough and simpler code is preferable in most cases)
- plugins: seek code slow (very complex to fix)
- Gamecube games (unlike Wii) sample rate should be slightly higher due to a hardware bug
  * https://dolphin-emu.org/blog/2017/11/03/dolphin-progress-report-october-2017/
  * https://github.com/dolphin-emu/dolphin/pull/6040
  * can be hard to impossible to detect when it's Wii or GC
  * not all games are coded expecting this (ex. Killer7 doesn't, some Sonic games do)
  * h4m videos have sample rate 0xBBAA/48042, acknowledging this
- some components/layouts are kinda strange and non-standard: AIX
- FSB Vorbis/etc: looping uses discard seeking, slow
  * noticeable on slow system when loop start is well into the file, ex. The 25th Ward's SLV_11
  *  > use vorbis_packet_blocksize to get samples to skip
   https://kaworu.ch/blog/2013/09/29/writting-ogg-slash-vorbis-comment-in-c/
- extensionless files don't work inside folders with extension ("folder.etc/file", "folder.etc\\file")

***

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
- winamp: unicode build problems with UNICODE Windows flag (MSVC default)
- foobar: info sometimes writes weird stuff "Bink > Binsamplerate" or "Xbox Med", stream index weird, etc
- audacious: some compiler warnings could be improved
- audacious: may not compile due to changes [here](https://github.com/kode54/vgmstream/pull/163).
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
- FSB5 PCM24/PCM32/VAG/XWMA: not implemented (no known games)
- Wwise Vorbis: unsupported existing variants: new 0x2a (examples needed)
- FSB4, VAG, Wwise, XWB: sfx or some tracks may loop when they shouldn't due to how loop detection works
- MSF MPEG: strange-sounding bgm_001.msf found in Caladrius Blaze
  * happens also on PS4 AT9, may be encoded like that?
- VAWX: inaccurate ATRAC3 total samples
- VAG: decoding and total samples slightly off in interleaved with double header files [Jak X]
  * "first short block" needed
- XNB: missing compression
- Metal Gear Solid HD collection music files: not enough files to implement
  * short variations of MSF and XWMA
- EA SCxx: 
  * missing N64 ADPCM (VADPCM) (not needed? DSP predecessor, with file coefs?)
  * some files could loop with .MAP/MSF companion files (to be tested)
- EA EAAudioCore formats (SNR+SNS, SPS, SNU)
  * EALayer3 discard modes are not 100% correct ATM (not very noticeable)
  * missing EASpeex (libspeex variant, for voices): common but probably not worth adding, there is a converter out there using EA's DLLs
  * missing other ids: not seen
- The Great Escape *.PSF (Xbox/PC): possibly PS-ADPCM variation
- Fahrenheit IMA partitio: https://github.com/rutsky/fahrenheit_music_extraction
- .s14: missing _L+_R support (current code can't work with custom codecs)
- MUSC: clicks every new block? decoding problems?
- Ghostbusters SMP: PS3 (ATRAC3), Wii, PC (MSADPCM)
- RD03: wrong last shortblock
- AAC mode in txth + bytes to samples
  * AAC/ ADTS HEADER, ADIF header also exists
  * https://web.archive.org/web/20040706164616/http://www.audiocoding.com:80/wiki/index.php?page=ADTS
  * https://web.archive.org/web/20040406211517/http://www.audiocoding.com:80/wiki/index.php?page=ADIF
  * https://web.archive.org/web/20040706164616/http://www.audiocoding.com:80/wiki/index.php?page=program_config_element
  * https://wiki.multimedia.cx/index.php/Understanding_AAC
- STRM in Cursed Castilla 3DS (.strm): unsupported AAC
  * needs a sample counter, as AAC are VBR and header doesn't have the value
- WAVE in Cursed Castilla 3DS (.wave): simple CWAV container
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
- VXN: segments could be played in the same stream instead of subsongs (formats needs to be figured out)
- FF11: movies using PSX_configurable, unknown layout (TXTH/GENH)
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
  - Gran Turismo PS2 games: ENGN
  - (existing?): .msc = .msh+msb
  - Seven: XABb (.xb+xh)
  - Sony PS2 XVAB (.xv), XSEH (.voi, .v, .se) [Sony framework SFXs, like RXWS]
  - Stormfront games .bnk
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
  * OKI-ADPCM / Circus-XPCM sample files (*.PCM),
  * Konami-Gungage-XA sample files (*.8) [raw dataheader is in other files]
  * BasiL-WPD sample files (*.WPD)
  * StudioMiris-WDT sample files (*.WDT)
  * Hayashigumi-KWF sample files (*.KWF)
  * jANIS-PX sample files (*.PX)
  * CLOVER-BW sample files (*.BW))
  * RAC IMA-ADPCM files from Star Trek: The Next Generation - A Final Unity PC game
- formats supported by towav 
  * 25 to Life (PC) .EMT (Ogg)
  * Crime Life: Gang Wars (PC) *.CMP
  * Emperor: Battle for Dune (PC) *.BAG
  * Full Spectrum Warrior (PC) *.SND
  * Hitman: Blood Money (PC/PS2) *.STR
  * Just Cause (PC) *.SAB
  * King Arthur (PS2) *.MUS
  * Made Man (PC) *.WWB
  * Marvel: Ultimate Alliance (PC) *.ZSM/*.ZSS (ext also used in PSP?)
  * MX vs ATV Unleashed (PC), *.WAV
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
- San Andreas playlist format?
- kma files in Warriors: Legends of Troy?
- Climax SND subfiles [Rocket Knight (PS3), SH Shattered Memories (PS2)]
- at3 falcom psp games: loop in external text file
- Key .ovk ogg container for voices
  * https://github.com/liclac/LBTools
  * container, not really audio
- Wizdom 3DS renamed .bcwav to .zic
- RayForce (Android) .asn: .mp3/.ogg container (loop list in the exe/so, in bytes)
- .SWD: bigfile + chunks with blocked layout [Conflict Desert Storm (GC/PS2)]
- .bsf: multi DSP [Battalion Wars (GC)]
- FWSE unknown IMA variation [Resident Evil 5 (PC)]
- .snd extra data+FSB [Climax dames: Rocket Knight (PS3), Shattered Memories (PS2)]
- .sts/stm: Fur Fighters (PS2)
- Blitz Games sfx mini PS-ADPCM or GC-ADPCM.
- BFSTP: inside .bard in Switch games (very similar to BFSTM) [Zelda BOTW, Mario Kart 8]
- Metal Gear Solid HD Vita: blocked format + extra 9tav/others (to be researched)
- Samurai Shodown Anthology: adpcm + inf GCADPCM
- X-Men Legends 2 Rise of Apocalypsis (PSP): .zss/zsm
- nst/rrds looping may be erratic in some Metroid Prime Hunters: First Hunt
- BINK: bink total samples is slightly off vs binkconv
- Opus SPS segmented: looping slightly off [Penny Punching Princess (Switch)]
- xma encoder delay bugs (not reading skips ok?): xwb xma1, eaxma, gtd (glitch at the beginning)

***

**unsupported/buggy codecs**
- PS-ADPCM/XA: not fully accurate (implementations vary, see xa_decoder.c)
- BNSF: uses float impl, slightly less accurate but much faster
  * swap with int DLL (slow): https://mega.nz/#!SU5S1aZY!Nmb3xUJvwOQfpPQw1C5sxM2nWYnByS86PRqFXICKacU
- BNSF type 2: unknown Siren14 variant [Tales of Zestiria sfx, idolmaster iOS voices]
- tri-ace PS2 music [Star Ocean 3, Valkyrie Profile 2]
  * streamed songs named .pk3 by the extractor (also some .020 = unlooped)
  * may be compressed ADPCM huffman-decompressed on the fly
  * https://pastebin.com/Zcv5XfjV
  * https://pastebin.com/2TgHKQ3T
- XVAG type 7: unknown PS ADPCM variant, could be improved [inFamous PS3]
- PCFX ADPCM: OKI ADPCM variant, needs new decoder + GENH (PCFX files are headerless)
  * mednafen, ffmpeg, foo_adpcm
- OKI ADPCM: unsupported games
  * foo_okiadpcm: https://gitlab.kode54.net/kode54/foo_adpcm/blob/master/foo_oki/foo_okiadpcm.cpp
- NXAP/.adp: Yamaha ADPCM variation, must be fixed [Time Crisis 4 PS3]
  * also missing looping
- ESS: unsupported Eugen Systems' games [RUSE, Wargame, Act of Aggression]
  * decoder: http://forum.xentax.com/viewtopic.php?f=17&t=15423
- Codemasters ADPCM: unsupported [DIRT, GRID]
  * decoder: http://forum.xentax.com/viewtopic.php?f=10&t=13681
- Ubi ADPCM: some versions unsupported?
  * DecUbiSnd: https://bitbucket.org/Zenchreal/decubisnd/downloads/
- Evolution engine sound [Warframe, Darkness II, Star Trek, Dark Sector]
  * http://forum.xentax.com/viewtopic.php?f=17&t=13701
- Fahrenheit/Indigo Prophecy ADPCM: unknown IMA variant
- ADX: EOF packet/footer not parsed, possibly not needed as vgmstream uses exact sample to stop
 * https://hcs64.com/mboard/forum.php?showthread=8687&showpage=116#post_50114
- ATRAC3: FFmpeg's decoding is a bit off, specially the first samples and with complex waveforms
- MED: Missing IMA 3-bit ADPCM
- Guitar Hero 2 last stream of half frame rate ignored in some files
- reset_mpeg may need to work like flush_mpeg (to be tested)
- .mediastream_s files in Watchmen: The End is Nigh
  - Ogg streams in PC
  - MPEG streams in PS3
- Para Para Paradise 2nd Mix: vox ADPCM
  * https://hcs64.com/mboard/forum.php?showthread=25044&showpage=1
- BINKA: bink audio [Titanfall 2, Scribblenauts DC]
- tri-ace AAC + Yamaha ADPCM: decoding slightly noisy ("Aska ADPCM")
- .SPSD decoding a bit incorrect in some files, missing looping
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
- KTAC: mutant VBR ATRAC9? (Kiniro no Corda 3)
- Wwise ADPCM: unknown (0x104: hist(2) + hist (2) + shift?(1) + 0xFF bytes) [Bayonetta 2 (Switch)]
- Last Rites (PC, 1997) unknown ADPCM in .DSF
- AIFC Relic Codec (MPEG-like)
- FFmpeg bugs:
  - simulated looping, potentially buggy with unknown formats
  - simulated Opus encoder delay
  - simulated ATRAC3 encoder delay
  - wrong encoder delay: ALAC, MP4, etc
  - wmapro end samples wrong
  - xwma 1ch 32000hz wrong (wma looks ok)
  - "-Wcast-align" not working (can't do aligned/unaligned memory)
- opus number of samples maybe fixed for all
- XVAG MP3 Surround: unknown actual 2ch > 6ch mapping
- fsb multichannel at9/celt faulty in some configs (unused?)


***

**encryption**
- SCD v1: unknown XMA encryption [Final Fantasy XI X360]
  * https://hcs64.com/mboard/forum.php?showthread=48142
- ABBP: encrypted content? [Final Fantasy Agito (Mobile)]
- New Tokyo Legacy: encrypted Ogg?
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

***

**cleanup / new features**

* tags: create RIFF with comment tags (ID3)
    * https://www.blisshq.com/music-library-management-blog/2016/02/16/music-players-support-wav-tags/#comment-2518539287
    * https://hydrogenaud.io/index.php/topic,88857.0.html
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
- xmplay tags
- xmplay TXTP config
- global: vgmstream should internally use "sample_t" instead of "sample" (subtle shadowing bugs)
- global: remove stack_alloc.h in the future 
  - kept around in case it's useful for quick C99 > c89 fixes
- blocked: add sub-interleave and remove _int decoder
- streamfile: simplify setup for custom streamfiles
- streamfile: remove bar streamfile
- bug: test encoder delay in ATRAC9
- clean: use AICA step rather than index
- global: frame_size for psx-cfg, adx, ms-ima, msadpcm, mtaf
- global: MSADPCM interleaved, use GENH interleaved MSADPCM
- clean: proper MTAF/MTA2 
  - probably better to use a streamfile to remove, since those are engine blocks
- aix: rename, free/etc layout in their own file
- fix/simplify layout decision in GENH
- plugin: disable/enable extensions
  * rather than vgmstream disabling accepted extensions (ex. ".wav") plugins should ignore those in a blacklist
- fix: dsp_bytes_to_samples, DSP frames can end before 0x08?
- ogg_vorbis clean calls/usage/init/ogg_vorbis_streamfile
- remove: .ace (zip format)
- clean MP3 decoder (use next block offset and consume)
- TXTH with subfile size and subfile offset + autodetect mode
- TXTH reverse: set "file" to play (can be used for raw data + subsongs)
  * ex Castlevania Chronicles, maximo army of zin, tribes, Mojipittan > data_size must be specified
- TXTP: add dummy channels to force ex. 5.0 > 5.1
- plugins.c: logaritmic fadeout
- streamfile->filesize may be better as off_t (ftello returns)
- substitute streamfile->open and other direct calls with accessors
- better signed/unsigned reading: read_s16be/read_u16le/read_s32be, read_u32le
- use DLL delayed loading configurable during compile (substitute functions)
- automate changelog?: https://github.com/ifcaro/Open-PS2-Loader
- rename num_streams > stream_count
- interleaved layout fails if frame size is 0
- clean unnecessary VGMSTREAM variables (ws_output_size)
- interleave_short_frame won't work in many cases of variable frame size (rarely used in practice)
- block_layout weird/incorrect behaviour when frame_size/samples_per_frame is 0
- coding_CBD2_int not actually used, bad name
- clean brstm/rwsd/cstr
? allow calls of less samples than block: can be used to simplify discard?
? use read_streamfile(size=0) to set offset? kill get offset?
- m3u: pass fake .txtp to force commands
- player.c: add 'player' so plugins only have to set stuff
- improve FFmpeg internals (frame size of sampleBufferBlock is not needed)
- streamfile buffer init not make bigger than filesize
- genh last interleave? (not very useful as it must be calculated manually)
- okami-8.adx using -mtune=native -march=native outputs minor bit diffs (not coef problem)
- tags: foobar cache tagfile / improve speed
- winamp: extension sprintf improve (theoretical buffer overflow)
- ffmpeg remove bink
- read helpers: read_16bitVE(x,y,be), read_24bitME
- get_blocked_samples
- test: write TXTP w/ subsongs
- TXTH: add xor key (IQ Remix)
