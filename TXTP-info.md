# TXTP FORMAT

TXTP is a mini-playlist file for various purposes:

### Play separate intro + loop files together as a single track
_bgm01.txtp_
```
#Ratchet & Clank (PS2)
BGM01_BEGIN.VAG
BGM01_LOOPED.VAG

# multi-files must define loops
loop_start_segment = 2 # 2nd file start
loop_end_segment = 2 # optional, default is last

#channel number must be equal, mixing sample rates is ok (uses first)
```

### Minifiles for formats without splitters (like good ol' .minipsf)
_bgm_12.txtp_
```
#Super Robot Taisen OG Saga - Masou Kishin III - Pride of Justice (Vita)
bigfiles/bgm.sxd2#12 #relative paths are ok too

# single files loop normally by default
# if defined it forces a full loop (0..num_samples)
#loop_start_segment = 1
```

### Play segmented subsongs as one
_song_01.txtp_
```
#Prince of Persia Sands of Time
# ranges with ~ to avoid so much C&P
amb_fx.sb0#254
amb_fx.sb0#122~144
amb_fx.sb0#121 #notice "#" works as config or comment

loop_start_segment = 3 #3rd segment = subsong 123, not 3rd subsong
```

### Channel mask for channel subsongs/layers
_music_Home_01.ps3.txtp_
```
#Final Fantasy XIII-2
#plays channels 1 and 2 = 1st subsong
music_Home.ps3.scd#c1,2

"music_Home_02.ps3.txtp"
#plays channels 3 and 4 = 2nd subsong
music_Home.ps3.scd#c3,4

# still 4 channels, just mutes some
```

To simplify, if the .txtp is empty (0 bytes) its filename is used directly:
"bgm.sxd2#12.txtp"
"Okami - Ryoshima Coast 1 & 2.aix#c1,2.txtp"


### Multilayered songs

TXTP "layers" play songs with channels/parts divided into files as one

_Nier Automata - BGM_0_012_song2.txtp_
```
# mix dynamic sections (2ch * 2)
BGM_0_012_04.wem
BGM_0_012_07.wem

mode = layers
```

_Life is Strange - BIK_E1_6A_DialEnd.txtp_
```
# bik multichannel isn't autodetectable so mix manually (1ch * 3)
BIK_E1_6A_DialEnd_00000000.audio.multi.bik#1
BIK_E1_6A_DialEnd_00000000.audio.multi.bik#2
BIK_E1_6A_DialEnd_00000000.audio.multi.bik#3

mode = layers
```

Note that some loop options may work erratically with this feature ATM.


### Channel mapping
TXTP now can swap channels, should allow custom channel mappings.
Note that channel masking applies after mappings. Format is:
```
#ch1 = first
file1.ext#m2-3  # "FL BL FR BR" to "FL FR BL BR"

#do note the order specified affects swapping
file2.ext#m2-3,4-5,4-6  # ogg "FL CN FR BL BR SB" to wav "FL FR CN SB BL BR"
```

### Force plugin extensions
vgmstream supports a few common extensions that confuse plugins, like .wav/ogg/aac/opus/etc, so for them those extensions are disabled and are expected to be renamed to .lwav/logg/laac/lopus/etc. TXTP can make plugins play those disabled extensions, since it calls files directly by filename.

Combined with TXTH, this can also be used for extensions that aren't normally accepted by vgmstream.


### More examples:

_Join "segments" (intro+body):_
```
#files must have same number of channels
Song001_intro.ogg
Song001_body.ogg
loop_start_segment = 2
```

_Join "layers" (ex. main+vocals):_
```
#files must have same number of samples
Song001_main.ogg
Song001_vocals.ogg
mode = layers
```
