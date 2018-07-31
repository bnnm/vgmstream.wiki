 ```
 sub_4F14C0      proc near               ; CODE XREF: sub_4F1800+3D↓p
                                         ; sub_4F1800+69↓p ...

 arg_0           = dword ptr  4
 arg_4           = dword ptr  8
 arg_8           = dword ptr  0Ch
 arg_C           = dword ptr  10h

                 mov     edx, [esp+arg_C]                   #
                 test    edx, edx                           #
                 jz      locret_4F17D8                      #
                 mov     eax, [esp+arg_4]                   #
                 shr     edx, 1                             #
                 mov     [ecx+10h], edx                     #
                 mov     edx, [esp+arg_8]                   #
                 push    ebx                                #
                 shr     edx, 1                             #
                 push    ebp                                #
                 mov     [ecx+4], eax                       #
                 add     eax, edx                           #
                 push    esi                                #
                 mov     esi, [esp+0Ch+arg_0]               #
                 xor     edx, edx                           #
                 cmp     [ecx+28h], dl                      #
                 push    edi                                #
                 mov     [ecx], esi                         #
                 mov     [ecx+18h], eax                     #
                 mov     [ecx+1Ch], esi                     #
                 mov     edi, 7                             #
                 jz      loc_4F15AF                         #
                 mov     [ecx+28h], dl                      #
                 xor     edx, edx                           # 
                 mov     dl, [eax]                          #  
                 and     edx, 0Fh                           # 
                 inc     eax                                #
                 
                 mov     [ecx+18h], eax                     #       
                 mov     eax, edx                           # 
                 mov     [ecx+14h], edx                     #       
                 sar     eax, 2                             #
               * mov     ebp, 2                             #
                 and     eax, ebp                           # sample &=2 
                 mov     edx, 1                             #
                 sub     edx, eax                           #
                 mov     eax, [ecx+14h]                     #
                 and     eax, edi                           #
                 mov     [ecx+20h], edx                     #
                 mov     edx, [ecx+8]                       #
                 mov     [ecx+14h], eax                     #
                 mov     edx, [ecx+edx*4+2Ch]               #
                 imul    edx, eax                           #
                 mov     eax, edx                           #
                 sar     eax, 3                             #
                 sar     edx, 2                             #
                 add     eax, edx                           #
                 imul    eax, [ecx+20h]                     #
                 mov     edx, [ecx+0Ch]                     #
                 add     edx, eax                           # sample += sample
                 mov     [ecx+24h], eax                     
                 mov     eax, edx                           # (copy sample)

                                                            # (clamp)
               * mov     ebx, 7FFFh                         # (test = 32767)
                 cmp     eax, ebx                           # if(sample > 32767)
                 mov     [ecx+0Ch], edx                     # (save sample)
                 jle     short loc_4F1562                   # FALS: goto -32768
                 mov     [ecx+0Ch], ebx                     # TRUE: sample = 32767
                 jmp     short loc_4F1570                   # 
 ; ---------------------------------------------------------------------------

 loc_4F1562:                             ; CODE XREF: sub_4F14C0+9B↑j
                 cmp     eax, 0FFFF8000h                    # if(sample <= -32768)
                 jge     short loc_4F1570                   # 
                 mov     dword ptr [ecx+0Ch], 0FFFF8000h    # sample = -32768

 loc_4F1570:                             ; CODE XREF: sub_4F14C0+A0↑j
                                         ; sub_4F14C0+A7↑j
                 mov     ax, [ecx+0Ch]                      # ? load sample
                 mov     [esi], ax                          # ? save sample

                 mov     eax, [ecx+1Ch]                     # ? table stuff
                 mov     esi, [ecx+8]                       # 
                 add     eax, ebp                           # 
                 mov     [ecx+1Ch], eax                     # 
                 mov     eax, [ecx+14h]                     # 
                 mov     eax, [ecx+eax*4+190h]              # 
                 add     esi, eax                           # step_index += table
                 mov     edx, 1                             # 
                 mov     [ecx+8], esi                       # (save step_index)
                 mov     eax, esi                           # 
                 jns     short loc_4F15A3                   # if(step_index < 0)
                 mov     dword ptr [ecx+8], 0               # step_index = 0
                 jmp     short loc_4F15AF                   # 

 loc_4F15A3:                             ; CODE XREF: sub_4F14C0+D8↑j
                 cmp     eax, 58h                           # if(step_index > 88)
                 jle     short loc_4F15AF                   # FALS: ignore
                 mov     dword ptr [ecx+8], 58h             # TRUE: step_index = 88
                                                            #
 loc_4F15AF:                             ; CODE XREF: sub_4F14C0+44↑j
                                         ; sub_4F14C0+E1↑j ...
                 mov     eax, [ecx+10h]                     #
                 mov     esi, [esp+10h+arg_C]               #
                 lea     edx, [edx+eax*2]                   #
                 cmp     edx, esi                           #
                 mov     [esp+10h+arg_0], edx               #
                 jbe     short loc_4F15CB                   #
                 sub     edx, ebp                           #
                 dec     eax                                #
                 mov     [esp+10h+arg_0], edx               #
                 mov     [ecx+10h], eax                     #

 loc_4F15CB:                             ; CODE XREF: sub_4F14C0+FF↑j
                 mov     eax, [ecx+10h]
                 test    eax, eax
                 jz      loc_4F1727

                                                            # upper nibble
 loc_4F15D6:                             ; CODE XREF: sub_4F14C0+25D↓j
                 mov     edx, [ecx+18h]                     # load? p_frame
                 movzx   eax, byte ptr [edx]                # byte = (uint8)*p_frame
                 shr     eax, 4                             # byte >>= 4 //upper nibble
                 mov     [ecx+14h], eax                     # save unsigned nibble

                                                            #(bizarro get sign)
                 sar     eax, 2                             # nibble >>= 2
                 and     eax, ebp                           # nibble &= 2
                 mov     edx, 1                             # sign = 1
                 sub     edx, eax                           # sign -= nibble //should get sign
               * mov     [ecx+20h], edx                     # save sign

                 mov     eax, [ecx+14h]                     # load unsigned nibble
                 and     eax, edi                           # nibble &= 7
                 mov     edx, [ecx+8]                       # ? load step_index?
                 mov     [ecx+14h], eax                     # save nibble
                 mov     edx, [ecx+edx*4+2Ch]               # ? load step
                 
                 imul    edx, eax                           # step *= nibble
                 mov     eax, edx                           # delta = step
                 sar     eax, 3                             # delta >>= 3
                 sar     edx, 2                             # step >>= 2
                 add     eax, edx                           # delta += step
                 imul    eax, [ecx+20h]                     # delta *= sign
                                                            # AKA: (signed)(nibble*step>>3 + nibble*step>>2)

               * mov     esi, [ecx+0Ch]                     # load hist1
                 add     esi, eax                           # hist1 += delta
                 mov     [ecx+24h], eax                     # (save delta? useless)
                 mov     eax, esi                           # sample = hist

                 cmp     eax, ebx                           # clamp sample
                 mov     [ecx+0Ch], esi
                 jle     short loc_4F1627
                 mov     [ecx+0Ch], ebx
                 jmp     short loc_4F1635
 ; ---------------------------------------------------------------------------

 loc_4F1627:                             ; CODE XREF: sub_4F14C0+160↑j
                 cmp     eax, 0FFFF8000h
                 jge     short loc_4F1635
                 mov     dword ptr [ecx+0Ch], 0FFFF8000h

 loc_4F1635:                             ; CODE XREF: sub_4F14C0+165↑j
                                         ; sub_4F14C0+16C↑j
                 mov     eax, [ecx+1Ch]
                 mov     dx, [ecx+0Ch]
                 mov     [eax], dx
                 mov     edx, [ecx+1Ch]
                 mov     eax, [ecx+14h]
                 add     edx, ebp
                 mov     [ecx+1Ch], edx
                 mov     esi, edx
                 mov     edx, [ecx+eax*4+190h]
                 mov     eax, [ecx+8]
                 add     eax, edx
                 mov     [ecx+8], eax
                 jns     short loc_4F1666
                 mov     dword ptr [ecx+8], 0
                 jmp     short loc_4F1672
 ; ---------------------------------------------------------------------------

 loc_4F1666:                             ; CODE XREF: sub_4F14C0+19B↑j
                 cmp     eax, 58h
                 jle     short loc_4F1672
                 mov     dword ptr [ecx+8], 58h

 loc_4F1672:                             ; CODE XREF: sub_4F14C0+1A4↑j
                                         ; sub_4F14C0+1A9↑j
                 mov     eax, [ecx+18h]
                 xor     edx, edx
                 mov     dl, [eax]
                 and     edx, 0Fh
                 inc     eax
                 mov     [ecx+18h], eax
                 mov     eax, edx
                 mov     [ecx+14h], edx
                 sar     eax, 2
                 and     eax, ebp
                 mov     edx, 1
                 sub     edx, eax
                 mov     eax, [ecx+14h]
                 and     eax, edi
                 mov     [ecx+20h], edx
                 mov     edx, [ecx+8]
                 mov     [ecx+14h], eax
                 mov     edx, [ecx+edx*4+2Ch]
                 imul    edx, eax
                 mov     eax, edx
                 sar     eax, 3
                 sar     edx, 2
                 add     eax, edx
                 imul    eax, [ecx+20h]
                 mov     edx, [ecx+0Ch]
                 add     edx, eax
                 mov     [ecx+24h], eax
                 mov     eax, edx
                 cmp     eax, ebx
                 mov     [ecx+0Ch], edx
                 jle     short loc_4F16CA
                 mov     [ecx+0Ch], ebx
                 jmp     short loc_4F16D8
 ; ---------------------------------------------------------------------------

 loc_4F16CA:                             ; CODE XREF: sub_4F14C0+203↑j
                 cmp     eax, 0FFFF8000h
                 jge     short loc_4F16D8
                 mov     dword ptr [ecx+0Ch], 0FFFF8000h

 loc_4F16D8:                             ; CODE XREF: sub_4F14C0+208↑j
                                         ; sub_4F14C0+20F↑j
                 mov     ax, [ecx+0Ch]
                 mov     [esi], ax
                 mov     esi, [ecx+1Ch]
                 mov     edx, [ecx+14h]
                 add     esi, ebp
                 mov     [ecx+1Ch], esi
                 mov     eax, [ecx+edx*4+190h]
                 mov     edx, [ecx+8]
                 add     edx, eax
                 mov     [ecx+8], edx
                 mov     eax, edx
                 jns     short loc_4F1706
                 mov     dword ptr [ecx+8], 0
                 jmp     short loc_4F1712
 ; ---------------------------------------------------------------------------

 loc_4F1706:                             ; CODE XREF: sub_4F14C0+23B↑j
                 cmp     eax, 58h
                 jle     short loc_4F1712
                 mov     dword ptr [ecx+8], 58h

 loc_4F1712:                             ; CODE XREF: sub_4F14C0+244↑j
                                         ; sub_4F14C0+249↑j
                 mov     edx, [ecx+10h]
                 dec     edx
                 mov     eax, edx
                 test    eax, eax
                 mov     [ecx+10h], edx
                 jnz     loc_4F15D6
                 mov     edx, [esp+10h+arg_0]

 loc_4F1727:                             ; CODE XREF: sub_4F14C0+110↑j
                 cmp     edx, [esp+10h+arg_C]
                 jnb     loc_4F17D4
                 mov     edx, [ecx+18h]
                 mov     byte ptr [ecx+28h], 1
                 movzx   eax, byte ptr [edx]
                 shr     eax, 4
                 mov     [ecx+14h], eax
                 sar     eax, 2
                 and     eax, ebp
                 mov     edx, 1
                 sub     edx, eax
                 mov     eax, [ecx+14h]
                 and     eax, edi
                 mov     [ecx+20h], edx
                 mov     edx, [ecx+8]
                 mov     [ecx+14h], eax
                 mov     edx, [ecx+edx*4+2Ch]
                 mov     esi, [ecx+0Ch]
                 imul    edx, eax
                 mov     eax, edx
                 sar     eax, 3
                 sar     edx, 2
                 add     eax, edx
                 imul    eax, [ecx+20h]
                 add     esi, eax
                 mov     [ecx+24h], eax
                 mov     eax, esi
                 cmp     eax, ebx
                 mov     [ecx+0Ch], esi
                 jle     short loc_4F1786
                 mov     [ecx+0Ch], ebx
                 jmp     short loc_4F1794
 ; ---------------------------------------------------------------------------

 loc_4F1786:                             ; CODE XREF: sub_4F14C0+2BF↑j
                 cmp     eax, 0FFFF8000h
                 jge     short loc_4F1794
                 mov     dword ptr [ecx+0Ch], 0FFFF8000h

 loc_4F1794:                             ; CODE XREF: sub_4F14C0+2C4↑j
                                         ; sub_4F14C0+2CB↑j
                 mov     eax, [ecx+1Ch]
                 mov     dx, [ecx+0Ch]
                 mov     [eax], dx
                 mov     edx, [ecx+1Ch]
                 mov     eax, [ecx+14h]
                 add     edx, ebp
                 mov     [ecx+1Ch], edx
                 mov     edx, [ecx+eax*4+190h]
                 mov     eax, [ecx+8]
                 add     eax, edx
                 mov     [ecx+8], eax
                 jns     short loc_4F17C8
                 pop     edi
                 pop     esi
                 pop     ebp
                 mov     dword ptr [ecx+8], 0
                 pop     ebx
                 retn    10h
 ; ---------------------------------------------------------------------------

 loc_4F17C8:                             ; CODE XREF: sub_4F14C0+2F8↑j
                 cmp     eax, 58h
                 jle     short loc_4F17D4
                 mov     dword ptr [ecx+8], 58h

 loc_4F17D4:                             ; CODE XREF: sub_4F14C0+26B↑j
                                         ; sub_4F14C0+30B↑j
                 pop     edi
                 pop     esi
                 pop     ebp
                 pop     ebx

 locret_4F17D8:                          ; CODE XREF: sub_4F14C0+6↑j
                 retn    10h
 sub_4F14C0      endp
 ```