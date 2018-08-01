```
# MSADPCM with changed nibble and hist order, other stuff seems the same

sub_4125A0      proc near               ; CODE XREF: sub_4016F0+81↑p

var_1C          = dword ptr -1Ch
var_18          = dword ptr -18h
var_14          = dword ptr -14h
var_10          = dword ptr -10h
var_C           = dword ptr -0Ch
var_8           = dword ptr -8
var_4           = dword ptr -4
arg_0           = dword ptr  8
arg_4           = dword ptr  0Ch
arg_8           = dword ptr  10h
arg_C           = dword ptr  14h

              * push    edi                         # ? save ?
                push    esi                         # ? save ?
                push    ebp                         # 
                mov     ebp, esp                    # 
                sub     esp, 1Ch                    # ? samples_left -= 28
                mov     edx, [ebp+arg_0]            # load p_frame
                mov     eax, [ebp+arg_4]            # load p_next_frame //value: frame_size = 0x18
                add     eax, edx                    # p_next_frame += p_frame //
                push    ebx                         # ? save p_buffer
                mov     esi, [ebp+arg_8]            # ? load p_buffer?
                mov     [ebp+var_8], eax            # save p_next_frame
                mov     al, [edx]                   # coef_index = (uint8)*p_frame[0]
                mov     di, [edx+1]                 # scale = (uint16)*p_frame[1]
                mov     cx, [edx+3]                 # hist2 = (uint16)*p_frame[3] //msadpcm does hist1 first (ex: BGM_Drum_LP writes fff0,fe62 in header order)
                mov     bx, [edx+5]                 # hist1 = (uint16)*p_frame[5]
                add     edx, 5                      # p_frame += 5
                mov     [ebp+arg_0], edx            # (save p_frame)

                mov     edx, [ebp+arg_C]            # channels = 2
                mov     [esi], cx                   # *p_buffer = hist2
                mov     [ebp+var_1C], esi           # ? save p_buffer
                lea     esi, [esi+edx*2]            # p_buffer += channels*2 //move buffer depending on channels
                add     edx, edx                    # channels += channels //channels*2
                mov     [esi], bx                   # *p_buffer = hist1
                add     esi, edx                    # p_buffer += channels //

                movzx   eax, al                     # (coef_index &= 0xFF)
                mov     edx, [ebp+arg_0]            # (load p_frame)
                add     edx, 2                      # p_frame += 2 //AKA: p_frame at nibbles start

                mov     [ebp+arg_8], esi            # ? save p_buffer
                mov     [ebp+arg_0], edx            # ? save p_frame
                
                mov     esi, dword_463084[eax*8]    # coef1 = msadpcm_table[coef_index*8+0]
                mov     eax, dword_463088[eax*8]    # coef2 = msadpcm_table[coef_index*8+1]
                mov     [ebp+var_14], esi           # (save coef1)
                mov     [ebp+var_18], eax           # (save coef2) 
                cmp     edx, [ebp+var_8]            # if (p_frame > p_next_frame)
                jnb     loc_412709                  # TRUE: end frame
                lea     ebx, [ebx+0]                # FALS: nop???

loc_412610:                                         #(loop A)
                mov     [ebp+var_4], 0              # scale = 0

loc_412617:                                         #(loop B)
                movsx   ecx, cx                     # hist2 = signed(hist2)
                imul    ecx, eax                    # predicted = hist2 * coef2
                movsx   eax, bx                     # hist1 = signed(hist1)
                imul    eax, esi                    # predicted += hist1 * coef1
                add     eax, ecx                    # sample = hist1 + hist2

                mov     cl, byte ptr [ebp+var_4]    # ? load nibble_shift //(low first)
                cdq                                 # sign extend eax into edx
                and     edx, 0FFh                   # ?
                shl     cl, 2                       # nibble_shift <<= 2
                lea     esi, [edx+eax]              # ? predicted = ? + predicted
                sar     esi, 8                      # predicted >>= 8

              * mov     eax, [ebp+arg_0]            # (load p_frame)
                movzx   edx, byte ptr [eax]         # load (uint8)byte
                shr     edx, cl                     # nibble >>= nibble_shift
                and     edx, 0Fh                    # nibble &= 0xf
                movsx   ecx, di                     # scale = signed(scale)
                mov     [ebp+arg_4], edx            # (save nibble)
                test    dl, 8                       # if (nibble is ???)
                jz      short loc_412656            # 
                lea     eax, [edx-10h]              # load scale
                imul    eax, ecx                    # nibble *= scale
                jmp     short loc_41265B            # 

loc_412656:                             ; CODE XREF: sub_4125A0+AC↑j
                mov     eax, ecx                    # ? 
                imul    eax, edx                    # ?

                                                    #(clamp16)
loc_41265B:                                         
                add     esi, eax                    # predicted += nibble
                cmp     esi, 0FFFF8000h             # if (predicted < -32768)
                jge     short loc_41266C            # T: ignore
                mov     esi, 0FFFF8000h             # F:  predicted = -32768
                jmp     short loc_41267A            # 
loc_41266C:
                cmp     esi, 7FFFh                  # if (predicted > 32767)
                mov     eax, 7FFFh                  # (prepare)
                cmovg   esi, eax                    # F:  predicted = 32767
loc_41267A:                            
                mov     edi, [ebp+arg_8]            # (load p_buffer)
                mov     edx, [ebp+arg_C]            # (load channels)
                mov     [edi], si                   # *p_buffer = predicted
                lea     edi, [edi+edx*2]            # p_buffer += channels*2
              * mov     [ebp+arg_8], edi            # (save p_buffer)
                
                mov     edx, [ebp+arg_4]            # (load nibble)
                mov     eax, ds:dword_43BC38[edx*4] # step = msadpcm_steps[nibble]
                imul    eax, ecx                    # step *= scale
                cdq                                 # ? copy sign to edx
                and     edx, 0FFh                   # ?
                add     eax, edx                    # step += ?
                mov     edx, 10h                    # 
                sar     eax, 8                      # step >> 8
                movzx   eax, ax                     # ? adjust new scale to 0x10
                cmp     ax, 10h                     # 
                mov     [ebp+arg_4], eax            # 
                cmovl   eax, edx                    # 
                mov     [ebp+arg_4], eax            # 
                movzx   eax, bx                     # 
                mov     [ebp+var_10], eax           # 
                movzx   eax, si                     # 
                mov     [ebp+var_C], eax            # 
                mov     eax, [ebp+var_4]            # 
                inc     eax                         # 
                mov     [ebp+var_4], eax            # 
                cmp     eax, 2                      # 
                jge     short loc_4126E6            # 
                mov     di, word ptr [ebp+arg_4]    # 
                mov     bx, word ptr [ebp+var_C]    # 
                mov     cx, word ptr [ebp+var_10]   # 
                mov     esi, [ebp+var_14]           # (restore coef1)
                mov     eax, [ebp+var_18]           # (restore coef2)
                jmp     loc_412617                  # loopB next byte
; ---------------------------------------------------------------------------

loc_4126E6:                             ; CODE XREF: sub_4125A0+12D↑j
                mov     eax, [ebp+arg_0]            # 
                inc     eax                         # 
                mov     [ebp+arg_0], eax            # 
                cmp     eax, [ebp+var_8]            # 
                jnb     short loc_41270C            # 
                mov     di, word ptr [ebp+arg_4]    # 
                mov     bx, word ptr [ebp+var_C]    # 
                mov     cx, word ptr [ebp+var_10]   # 
                mov     esi, [ebp+var_14]           # (restore coef1)
                mov     eax, [ebp+var_18]           # (restore coef2)
                jmp     loc_412610                  # loopB next byte
; ---------------------------------------------------------------------------

loc_412709:                             ; CODE XREF: sub_4125A0+64↑j
                mov     edi, [ebp+arg_8]            # 

loc_41270C:                             ; CODE XREF: sub_4125A0+150↑j
                sub     edi, [ebp+var_1C]           # 
                sar     edi, 1                      # 
                mov     eax, edi                    # 
                pop     edi                         # 
                cdq                                 # 
                idiv    [ebp+arg_C]                 # 
                pop     esi                         # 
                pop     ebx                         # restore 
                mov     esp, ebp                    # 
                pop     ebp                         # 
                retn                                # 
sub_4125A0      endp                                # 
```
