# RIPPING HCA KEYS
CRIWARE uses HCA, that most devs encrypt audio = not playable with vgmstream. Here are some tips about extracting keys. You need a hex editor, I recommend HxD (https://mh-nexus.de/en/hxd/).

**Important**: don't extract .hca from .awb/acb to test files. Some .awb/acb have a subkey and extracting .hca loses it and makes things harder to test, just accept .awb as-is in your life.

**Note about USM keys** USM videos can be encrypted too. Key is sometimes shared with hca, sometimes isn't. But  due to how USM encryption works it's fairly easy (if a bit time consuming) to reverse the key with just the video, as long as they have some blank data (TODO).

## UNITY WITH CRIWARE INIT
Games using Unity almost always store keys in plaintext as a string (like "12345"). HCA key strings are simple numbers in text form but can't start with "0" and have max value of "18446744073709551615".

Most of the time this string is in a file/mono script called `CriWareInitializer`, near a `StreamingAssets` text inside (this is a feature of the CRI SDK, so it's mostly standard).

In turn this script may be inside `level0/level1` (or other early `levelX`), `globalgamemanagers`, `resources.assets`, `unity default resources` and similar packages, and shouldn't be inside resource files or those with long, funny numbers (except maybe `000...000`). There is no standard place.

A simple way to find it would be zipping most of the files then searching for `StreamingAssets` text (may appear in multiple places, keep looking), key string may will be close. Sometimes Unity uses compressed assets and you need to decompress first though (string may become `SteamingAs`+bytes), though a key string shouldn't be compressed so even with a hex editor is pretty easy to find like that.

If that fails or file is compressed, try Unity AssetStudio (https://github.com/Perfare/AssetStudio). Load a bunch of those files (be aware that it's prone to crash when loading too many/wrong files, and that files like `level0` also load related files automatically) and find `CriWareInitializer` or similar "Asset". Then select it, `extract > raw > selected assets` and open those with a hex editor and you should have the key in text near `StreamingAssets`. If that fails just load more things, extract raw everything, keep looking.

Note that in rare cases (few mobile games) there is a base key for default files and another for downloaded assets, so may need to repeat the above with the downloaded data.

Now test the key (see *TESTING*). If it doesn't work or you couldn't find that read bewow.

## UNITY WITH GLOBAL METADATA
Sometimes we do find the key string just fine, but it simply doesn't work, or no `CriWareInitializer` can be found around, or there is one but doesn't have any key.

This means key is elsewhere (found key is just to mislead), typically inside `global-metadata.dat` (a companion file in `/Data/Managed/Metadata/`) near other CRI strings. Just open that with a hex editor, and try to find some key-looking string near `CRIWARE` (usually near errors).

Since that's not so easy you can also do this. Get Il2CppDumper (https://github.com/Perfare/Il2CppDumper), find game's Unity main (typically `GameAssembly.dll` or `libil2cpp.so`, not base .exe) plus `global-metadata.dat`. Then call `Il2CppDumper.exe`, select main and metadata. This makes a bunch of files to help reversing the main (you can read those too but aren't too useful for this).

Main thing you want is `stringliteral.json`, that should contain the actual key somewhere. If you have *notepad++*, open find dialog, select search mode "regular expression", find `"[1-9][0-9]+"` (this finds strings that look like hca keys). Another option is using *notepad++*'s *edit > line edit operations > sort lines* as it groups numbers together.

If you found some number that looks big enough (tiny numbers like "32" are unlikely to be keys) test it, repeat until some number works.

Sometimes main is encrypted/obfuscated and needs to be decrypted first before it can be used with Il2CppDumper (TODO). Meanwhile you can use `strings2.exe global-metadata.dat > out.txt`, open result with *notepad++*, and use a regex search like `[1-9][0-9]{6,19}`. If you have grep.exe (included with GIT, set in path) also try `grep.exe -Eo '[1-9][0-9]{4,19}' out.txt  > out.grep.txt` for a quicker list.

If that also fails key may be in code somewhere, or use an `authenticationFile`. This file is (seemingly) just a file with the key inside, in text form (for example "fgoaudioinfo.bytes"), so sometimes you can just .zip with no compression + use strings2.exe + the above to find this key.

## UNITY BINARIES
Sometimes key is in executable and maybe somewhat obfuscated. In those cases you can use https://github.com/djkaty/Il2CppInspector or https://github.com/Perfare/Il2CppDumper + IDA/Ghidra to get keys:
- unzip, open
- drag global-metadata.dat + unity exe (`GameAssembly.dll`, `libil2cpp.so`)
- select "python script for disassemblers", press export to generate il2cpp.py/.json/.h
  - Il2CppDumper generates a similar .py but haven't tested it
- load exe/dll/etc in IDA
- after base import (can be done before full auto analysis), press ALT+F7 / run script
- select .py, wait a long while
- find calls like CriAtomExAcb_Decrypt, CriWareDecrypter_Initialize and so on and see where are they called and params = keys
  - ex. CriAtomExAcb_Decrypt loads keys in code [ALTDEUS (PC)]
  - ex. CriKey__Get (used after CriWareDecryptedConfig__ctor, inside some sound init function) manually transforms 2 ints to strings and concats them for the final key [TouHou Danmaku Kagura (Android)]

In rare cases global-metadata.bin is XOR'ed/encrypted and needs to be fixed first. Sometimes it's easy enough, others one could try reversing libunity.so/UnityPlayer.dll/etc, that usually loads and decrypts it (look for "global-metadata.dat" strings).

If that fails, you can make a memdump and look for the decrypted global-metadata.bin. MEtadata usually starts with AF1BB1FA 18000000 (unity ID + version), but in some case (obfuscation?) ID can be null: 00000000 18000000. Max can be found like: (offset at 0x108) + (size at 0x10c).

## BINARIES / MEMORY DUMPS
In some cases the key may be in the main .exe/dll/so/eboot.bin and similar main files, or generated/copied in some way into memory when the game starts. You could try IDA/Ghidra + looking for obvious loader functions or key related addresses/constants (see the above), but often that takes too long. For cases where key is on exe/memory we can instead semi brute-force it with vgmstream. This method doesn't always work but has found quite a few keys for me.

I don't have anything decently automated ready, but for now: go to hca.c, uncomment `#define HCA_BRUTEFORCE` (may tweak tests in `bruteforce_hca_key_bin` if file is big to improve speed), compile, prepare a "key file" (see below), play .awb/acb/hca with newly compiled "bruteforcing vgmstream", wait a long while untils possible keys are written to console output.

As for preparing a "key file", you have 3 ways (bruteforcer above tries to find one):
- text list: use strings2.exe on exe/memdump and rename output to `keys.txt` (faster but works less often).
- binary list: rename exe/memdump to "keys.bin" as-is.
- classic bruteforce: make a file named `keys.num`. This starts the typical "try every number until the end". HCA keys are 64b meaning it's not feasible to reverse most of them, but in rare cases devs are dumb enough to use 32b keys, which is achievable in a few hours. So maybe try this too.

Easiest and fastest would be trying exes as keys.bin first. This works well for things like custom or UE exes, while Unity exes having keys is less common. Note that Switch exes (`main`) must be decompressed first with programs like nsnsotool. Protected/encrypted exes (such as iOS) may actually work too as keys can be in a separate section, but best would be having a decrypted version. While exes work often, some games (Switch particularly) may read/make keys from several commands, which the bruteforcer can't really handle. Keys usually show up as a single value in decompilations though.

To make a memdump, first play until the game is playing some BGM (ex. title screen), key should be in memory at that point. Then:
- Windows games: open the task manager, right click on process > make memory dump > accept open folder. 
  - Note this dump may contain crap from your system so don't go around sharing it too casually.
- Switch games: I've had some success using a Switch emu and dumping its memory like described above
- Android games: you can probably use one of those malware-ridden emus like BlueStacks. 
  - Preferably, if you have a rooted phone you can dump memory like this: (too long to explain, ask nicely and not too often and I can probably do it myself)

This often works even when data is encrypted, since devs will need to copy the plaintext key into memory then it'll the there hanging around for a while, but clever devs can work extra hard to remove that part of memory so it isn't 100% safe (but most of the time it'll work).

Note that memory is limited, meaning that after key is used game may overwrite the value at some point. IOW try to dump memory shortly after game is initialized and not much has happened to minimize chances of key being gone. Also, CRI libs need to copy the key into memory at some point (afaik), but I assume it's possible that in games with keys in exe code some CRI libs don't leave enough memory data to be of use, so you may still need to IDA/Ghidra the darn thing.


## TESTING
Copy the numeric keystring to a txt file (don't add a new line/enter), for example just `123456789`. Then rename it so it's just `.hcakey` (empty name + extension). Earlier Windows versions may need an extra dot to rename it correctly: `.hcakey.`.

Play with vgmstream (again, use the .awb instead of extracting .hca) and see how it goes. Wrong keys will give mostly silent files with a bunch of clicks.


## SHARING
If all went well and you got the key, be cool and post it in some forum thread or discord or commit to github (https://github.com/losnoco/vgmstream/blob/master/src/meta/hca_keys.h) so everybody can benefit from your work.


## ADXKEY
If your .awb has ADX is inside an .awb you'll need this instead:
- extract internal .adx first (hex edit or use vgmtoolbox's adx extractor)
  - remember it's best to keep/use the `.awb` once key is found/added
- get VGAudio's `VGAudioTools.exe`
- use `VGAudioTools.exe file.adx`
- should write one or two keycodes, try them (see TESTING, name the file `.adxkey` in this case)
  - .adxkey works with .awb as well

Due to technical reasons sometimes this may not be the exact keycode the game uses. For preservation purposes try to fiddle a bit with IDA/Ghidra and recover the original key too; if you can't and are commiting this key to vgmstream remember to make a note about not being the real key.
