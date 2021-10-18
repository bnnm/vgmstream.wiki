```
undefined __stdcall xa_expand_2ch_FUN_0605f4a4(undefined
             undefined         r0:1           <RETURN>
             undefined2        r4:2           coef2
             undefined2        r5:2           coef1
             undefined4        r6:4           i
             undefined4        r7:4           j
             undefined4        r2:4           sbuf
             undefined2        r9:2           hist1
             undefined2        r10:2          hist2
             undefined4        r11:4          shift
             undefined4        r12:4          sample_max
             undefined4        r13:4          sample_min
             undefined4        r8:4           sample3     
                                                          
                                                          
                                                          
             undefined2        r8:2           nibbles
             undefined4        r8:4           sample2     
                                                          
             undefined2        r8:2           sample4
                             xa_expand_2ch_FUN_0605f4a4
                                                       
        0605f4a4 68 63           mov        i,r8
        0605f4a6 60 73           mov        j,r0
        0605f4a8 48 21           shar       r8
        0605f4aa 40 08           shll2      r0
        0605f4ac 30 8c           add        r8,r0
        0605f4ae 70 10           add        0x10,r0
        0605f4b0 08 1c           mov.b      @(r0,r1),sample3
        0605f4b2 60 63           mov        i,r0
        0605f4b4 48 18           shll8      sample3
        0605f4b6 c8 01           tst        0x1,r0
        0605f4b8 8b 01           bf         LAB_0605f4be
        0605f4ba 48 08           shll2      nibbles
        0605f4bc 48 08           shll2      nibbles
                             LAB_0605f4be                                    XREF[1]:     0605f4b8(j)  
        0605f4be d0 89           mov.l      @(DAT_0605f6e4_FMASK,pc),r0                      = 0000F000h
        0605f4c0 28 09           and        r0,nibbles
        0605f4c2 60 b3           mov        shift,r0
        0605f4c4 68 8f           exts.w     sample2,sample2
        0605f4c6 c8 01           tst        0x1,r0
        0605f4c8 89 00           bt         LAB_0605f4cc
        0605f4ca 48 01           shlr       sample2
                             LAB_0605f4cc                                    XREF[1]:     0605f4c8(j)  
        0605f4cc c8 02           tst        0x2,r0
        0605f4ce 89 00           bt         LAB_0605f4d2
        0605f4d0 48 09           shlr2      sample2
                             LAB_0605f4d2                                    XREF[1]:     0605f4ce(j)  
        0605f4d2 c8 04           tst        0x4,r0
        0605f4d4 89 01           bt         LAB_0605f4da
        0605f4d6 48 09           shlr2      sample2
        0605f4d8 48 09           shlr2      sample2
                             LAB_0605f4da                                    XREF[1]:     0605f4d4(j)  
        0605f4da c8 08           tst        0x8,r0
        0605f4dc 89 00           bt         LAB_0605f4e0
        0605f4de 48 19           shlr8      sample2
                             LAB_0605f4e0                                    XREF[1]:     0605f4dc(j)  
        0605f4e0 68 8f           exts.w     sample2,sample2
        0605f4e2 25 9f           muls.w     hist1,coef1
        0605f4e4 48 18           shll8      sample2
        0605f4e6 00 1a           sts        macl,r0
        0605f4e8 24 af           muls.w     hist2,coef2
        0605f4ea 38 0c           add        r0,sample2
        0605f4ec 00 1a           sts        macl,r0
        0605f4ee 38 0c           add        r0,sample2
        0605f4f0 6a 93           mov        hist1,hist2
        0605f4f2 48 19           shlr8      sample2
        0605f4f4 68 8f           exts.w     sample2,sample2
        0605f4f6 38 c7           cmp/gt     sample_max,sample4
        0605f4f8 8b 03           bf         LAB_0605f502
        0605f4fa 22 c1           mov.w      sample_max,@sbuf
        0605f4fc 69 c3           mov        sample_max,hist1
        0605f4fe 00 0b           rts
        0605f500 72 02           _add       0x2,sbuf
                             LAB_0605f502                                    XREF[1]:     0605f4f8(j)  
        0605f502 3d 87           cmp/gt     sample4,sample_min
        0605f504 8b 03           bf         LAB_0605f50e
        0605f506 22 d1           mov.w      sample_min,@sbuf
        0605f508 69 d3           mov        sample_min,hist1
        0605f50a 00 0b           rts
        0605f50c 72 02           _add       0x2,sbuf
                             LAB_0605f50e                                    XREF[1]:     0605f504(j)  
        0605f50e 22 81           mov.w      sample4,@sbuf
        0605f510 69 83           mov        sample4,hist1
        0605f512 00 0b           rts
        0605f514 72 02           _add       0x2,sbuf

```