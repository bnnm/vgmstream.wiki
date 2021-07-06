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

This means key is elsewhere, typically inside `global-metadata.dat` (a companion file in `/Data/Managed/Metadata/`) near other CRI strings. Just open that with a hex editor, and try to find some key-looking string near `CRIWARE` (usually near errors).

Since that's not so easy you can also do this. Get Il2CppDumper (https://github.com/Perfare/Il2CppDumper), find game's Unity main (typically `GameAssembly.dll` or `libil2cpp.so`, not base .exe) plus `global-metadata.dat`. Then call `Il2CppDumper.exe`, select main and metadata. This makes a bunch of files to help reversing the main (you can read those too but aren't too useful for this).

Main thing you want is `stringliteral.json`, that should contain the actual key somewhere. If you have *notepad++*, open find dialog, select search mode "regular expression", find `"[1-9][0-9]+"` (this finds strings that look like hca keys).

If you found some number that looks big enough (tiny numbers like "32" are unlikely to be keys) test it, repeat until some number works.

Sometimes main is encrypted/obfuscated and needs to be decrypted first before it can be used with Il2CppDumper (TODO). Meanwhile you can use `strings2.exe` on global metadata, open result with *notepad++*, and use a regex search like `[1-9][0-9]{6}[0-9]+`.

If that also fails key may be in code somewhere, or use an `authenticationFile` (to be researched).

## BINARIES
If the game doesn't use Unity or other complex engine, it's possible key is in the .exe and similar main files.

Sometimes you can try IDA + looking for obvious loader functions or key related addresses/constants, but often that takes too long. In those cases we can try semi brute-forcing with vgmstream. This method doesn't always work but has found a couple of keys for me.

Since I don't have anything decently automated ready (see hca.c) report for now.

## TESTING
With the keystring in hand (remove " quotes) convert it to hex first (ex. https://www.rapidtables.com/convert/number/decimal-to-hex.html). Then you add 0s until there are 16 chars (8 bytes), example:
- keystring "12345"
- hex 3039
- padded with 0s: 0000000000003039

Now create an empty `.hcakey` file (in earlier Windows versions add an extra dot: `.hcakey.`). Open with a hex editor, paste the padded hex number and save the file.

Play with vgmstream (again, use the .awb instead of extracting .hca) and see how it goes. Wrong keys will give mostly silent files with a bunch of clicks.


## SHARING
If all went well and you got the key, be cool and post it in some forum thread or discord or commit to github (https://github.com/losnoco/vgmstream/blob/master/src/meta/hca_keys.h) so everybody can benefit from your work.
