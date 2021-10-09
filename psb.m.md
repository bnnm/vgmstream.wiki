*.psb.m + *.bin are M2's encrypted and compressed archives.

psb.m has names + offsets pointing to .bin, that has .psb:
- https://github.com/farmerbb/RED-Project/wiki/Castlevania-Anniversary-Collevgction
- https://github.com/UlyssesWu/FreeMote/wiki/CommandLine-Usage-for-Tools


Like:
```
MArchiveBatchTool.exe fullunpack --keep alldata.psb.m zlib {key}

PsbDecompile info-psb sound_info.psb.m -k {key-hex}
```

Default (most common) key is `+6ZU4rBUftNHH`. Other keys are usually in plain text in the exe, near "psb" strings or first strings.
