### Channel mixing
**`#m(op),(...),(op)`**: mix channels in various ways by specifying multiple comma-separated sub-commands:

Possible operations:
- `N-M`: swaps M with N
- `N+M*(volume)`: mixes M * volume to N
- `N+M`: mixes M to N
- `N*(volume)`: changes volume of N
- `N=(volume)`: limits volume of N
- `Nd`: downmix (remove) N ('pulling' all following channels backward)
- `ND`: downmix (remove) N and all following channels
- `Nu`: upmix (insert) N ('pushing' all following channels forward)
- `N(type)(time-start)+(time-length)`: defines a fade
  * `type` can be `{` = fade-in, `}` = fade-out, `(` = crossfade-in, `)` = crossfade-out
    * crossfades are tuned to use when changing between tracks
  * using multiple fades in the same channel will cancel previous fades
    * may only cancel when fade is after previous ones
    * `}` then `{` makes sense, but `}` then `}` will make a funny volume bump
- `N^(volume-start)~(volume-end)=(shape)@(time-pre)~(time-start)+(time-length)~(time-last)`: defines full fade envelope
  * full definition of the above to allow precise volume changes over time (not necessarily fades, as you could set length 0 for volume "bumps")
  * pre/post may be -1 to set "file start" and "file end"
  * `(shape)` can be `{` = fade, `(` = crossfade, other values are reserved for internal testing and may change anytime

Considering:
- `N` and `M` are channels (*current* value after previous operators are applied)
- channel 1 is first
- channel 0 is shorthand for all channels where applicable (`0*V`, `0=V`, `0^...`)
- may use `x` instead of `*` and `_` instead of `:` (for mini-TXTP)
- `(volume)` is a `N.N` decimal value where 1.0 is 100% base volume
  - negative volume inverts the waveform (for weird effects)
- `(time)` can be `N:NN(.n)` (minutes:seconds), `N.N` (seconds) or `N` (samples)
  - represents the file's global play time, so it may be set after N loops
  - beware of `10.0` (ten seconds) vs `10` (ten samples)
  - may not work with huge numbers (like several hours)
- adding trailing channels must be done 1 by 1 at the end (for stereo: `3u,4u,(...)`
- nonsensical values are ignored (like referencing channel 3 in a stereo file)

Main usage would be creating stereo files for games that layer channels.
```
# quad to stereo: all layers must play at the same time
# - mix 75% of channel 3/4 into channel 1/2, then drop channel 3 and 4
song#m1+3*0.75,2+4*.75,3D

# quad to stereo: only channel 3 and 4 should play
# - swap channel 1/2 with 3/4, then drop channel 3/4
song#m1-3,2-4,3D

# also equivalent, but notice the order
# - drop channel 1 then 2 (now 1)
song#m1d,1d
```
Proper mixing requires some basic knowledge though, it's further explained later. Order matters and operations are applied sequentially, for extra flexibility at the cost of complexity and user-friendliness, and may result in surprising mixes. Try to sticking to macros and simple combos, using later examples as a base.

Mixing must be supported by the plugin, otherwise it's ignored (there is a negligible performance penalty per mix operation though).

Note that after downmixing manually, channel layout (channel-to-speaker mappings) is *not* modified and must be changed manually, see macros for automated operations.

### Macros
**`#@(macro name and parameters)`**:

Manually setting values gets old, so TXTP supports a bunch of simple macros. They automate some of the above commands (analyzing the file), so order still matters.
- `layer N (channels)`: mixes selected layers to N channels adjusting volume as needed
  * channels may be ommited for all layers
  * channels can be multiple comma-separated channels or N~M ranges
- `track N (channels)`: mixes selected channels to N channels adjusting volume as needed
  * channels can be multiple comma-separated channels or N~M ranges
- `downmix N`: applies common downmixings and sets channel layout
  * N can be 3 to 8 (ignored if mapping is not known or N is bigger than actual channels)
  * this is what typically is done by plugins if you don't have enough speakers
- `volume N`: sets volume V to all channels
  * equivalent to `#m0*N`
- `crosstrack N M`: crossfades between Nch tracks after every loop, up to M tracks
  * resulting channels is N
  * loop count is adjusted as needed
  * M may be ommited for all tracks
- `crosslayer N L`: crossfades Nch layers to the main track after every loop
  * resulting channels is channels/N
  * loop count is changed to N
  * M may be ommited for all tracks

Macros may be combined but note that may apply after other options.

```
# uses 2ch track1 (exploration) in the first loop, changes to 2ch track2 (combat) in the second
ffxiii2-eclipse.scd#@crosstrack 2

# uses 2ch layer1 (base melody) in the first loop, adds 2ch layer2 (percussion) to layer1 in the second
okami-ryoshima_coast.aix#@crosslayer 2

# uses 4ch track1 (sneaking) in the first loop, changes to 4ch track2 (action) in the second, ignores 4ch track3 (sfx)
# each layers are then mixed to stereo
mgs4-bgm_ee_alert_01.mta2#@crosstrack 4 2#@layer 2
```

***

### Channel layout
**'#M=(type)`**: override channel layout (channel-to-speaker config).

Layout is set for few formats, and must be supported by the plugin. Available types:
- `none`: removes layout (plugin default)
- `wav`: uses standard mappings (uses LFE) from WAV/AAC/etc
- `xiph`: uses alternate mappings (uses FC) from OGG

When using segments layout is inherited from the format, but not when mixing layers (since total channels change).


***

## MIXING
Sometimes games use multiple channels in uncommon ways, for example as layered tracks for dynamic music (like main+vocals), or crossfading a stereo song to another stereo song. In those cases we normally would want a stereo track, but vgmstream can't guess how channels are used (since it's game-dependant). To solve this via TXTP you can set mixing output and volumes manually.

A song file is just data that can contain a (sometimes unlimited) number of channels, that must play in physical speakers. Standard audio formats define how to "map" known channels to speakers:
- `1.0 WAV  FC`
- `2.0 WAV  FL, FR`
- `2.1 WAV  FL, FR, LF`
- `4.0 WAV  FL, FR, SL, SR`
- `5.1 WAV  FL, FR, FC, LF, SL, SR`
- `5.1 AC3  FL, FC, FR, SL, SR, LF`
- `5.1 AAC  FC, FL, FR, SL, SR, LF`
- ... (channels in order, where FL=front left, FC=front center, etc)

If you only have stereo speakers, when playing a 5.1 file your player may silently transform to stereo, as otherwise you would miss some channels. But a game song's channels can be various things: standard mapped, per-format map, per-game, multilayers combined ("downmixed") to a final stereo file, music then all language tracks, etc. So you need to decide which channels drop or combine and their individual volumes via mixing.

Say you want to mix 4ch to 2ch (ch3 to ch1, ch4 to ch2). Due to how audio signals work, mixing just combines (adds) sounds. So if channels 1/2 are LOUD, and channels 3/4 are LOUD, you get a LOUDER channel 1/2. To fix this we set mixing volume, for example: `mix channel 3/4 * 0.7 (-3db/30% lower volume) to channel 1/2`: the resulting stereo file is now more listenable. Those volumes are just for standard audio and may work ok for every game though.

All this mean there is no simple, standard way to mix, so you must experiment a bit.


### MIXING EXAMPLES
```
# downmix 4ch layers to stereo (this may sound too loud)
song#m1+3,2+4,3D

# boost volume of all channels by 30%
song#m0*1.3

# downmix 4ch layers to stereo with adjusted volume first
song#m0*0.5,1+3,2+4,3D

# boost but limit volume
# (highs don't go too high, while lows sound louder)
song#m0*1.3,0=1.0

# downmix stereo to mono (ignored if file is 1ch)
zelda-cdi.xa#m1d

# copy ch1 to ch2
zelda-cdi.xa#m2*0.0,2+1

# downmix 5.1 wav (FL FR FC LFE RL RR) to stereo
# (uses common -3db mixing formula: Fx=Fx + FC*0.707 + Rx*0.707)
song#m1+3*0.707,2+3*0.707,1+5*0.707,2+6*0.707,3D

# mask sfx track ch3 in a 6ch file
song#m3*0.0

# add a fake channel to a 5ch file
sf5.hca#m6u

# swap ch1 and 2 then change volume to the resulting swapped channel
song#m1-2,2*0.5

# mix 50% of channel 3 into 1 and 2, drop 3
song#m1+3*0.5,2+3*0.5,3d

# fade-in ch3+4 percussion track layer into main track, downmix to stereo
# (may be split in multiple lines, no difference)
okami-ryoshima_coast.aix#l2
commands = #m3{1:10~0:05         # loop happens after ~1:10
commands = #m4{1:10~0:05         # ch3/4 are percussion tracks
commands = #m1+3*0.707,2+4*0.707 # ch3/4 always mixed but silent until 1:10
commands = #m3D                  # remove channels after all mixing

# same with full definition (use the above though)
okami-ryoshima_coast.aix#l2
commands = #m1^0.0~1.0@20.0~23.0
commands = #m3^1.0~0.0@20.0~23.0
commands = #m1+3*1.0,2+4*1.0,3D

# same but fade-out percussion after second loop
okami-ryoshima_coast.aix#l3
commands = #m3{1:10~0:05,3}2:20~0:05
commands = #m4{1:10~0:05,4}2:20~0:05
commands = #m1+3*0.707,2+4*0.707,3D

# crossfade exploration and combat sections after loop
ffxiii-2~eclipse.aix
commands = #m1}1:50~0:15,m2}1:50~0:15
commands = #m3{1:50~0:15,m4{1:50~0:15
commands = #m1+3,2+4,3D  # won't play at the same time, no volume needed

# mix one stereo segment with a mono segment
intro-stereo
loop-mono#m2u

# remap: "FC FL FR BC BL BR" to "FL FR FC RC RL RR"
song#m1-2,2-3,4-5,5-6

# ghetto voice removal
song
commands = #m3u,3+1*-1.0,4u,4+2*-1.0
commands = #m1+4,2+3,3d,3d
```

Note how order subtly affects end results:
```
# after silencing channel 1 mixing is meaningless
song#m1*0.0,2+1

# allowed but useless or ignored
song#m1u,1d,1-1,1*1.0,11d,7D

# this creates a new ch1 with 50% of ch2, total 3ch
song#m1u,1+2*0.5

# so does this
song#m3u,3+2*0.5,1-3

# this may not be what you want
# (result is a silent ch1, and ch2 with 50% of ch3, assuming ch3 exists)
song#m1+2*0.5,1u

# for a 2ch file 2nd command is ignored, since ch2 is removed after 1st command
song#m1d,2+1*0.5

# ignores first 1d, rest is ok
intro#m1d
main#m1d,2*0.5
```
