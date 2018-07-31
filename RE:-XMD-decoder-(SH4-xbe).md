```
sub_17AE0

 var_8           = dword ptr -8
 var_1           = byte ptr -1
 arg_0           = dword ptr  8
 arg_4           = dword ptr  0Ch

   push    ebp                  
   mov     ebp, esp
   sub     esp, 8
   push    ebx
   mov     [ebp+var_1], 7        
   mov     eax, [ebp+arg_4]     
   mov     ebx, [ebp+arg_0]     
   mov     cl, [eax]
   mov     [ebx], cl
   inc     eax
   inc     ebx
   mov     ch, [eax]
   mov     [ebx], ch
   inc     eax
   inc     ebx
   mov     dl, [eax]
   mov     [ebx], dl
   inc     eax
   inc     ebx
   mov     dh, [eax]
   mov     [ebx], dh
   inc     eax
   inc     ebx
   push    dx                   
   push    cx                   

   mov     ecx, 0               # scale = 0
   mov     cx, [eax]            # load 
   add     eax, 2               # p_frame += 2 //skip scale
   shl     ecx, 0Eh             # scale <<= 14
   mov     [ebp+var_8], ecx     # save scale

loc_17B1E:                      #(loop: next byte)

   mov     ecx, [ebp+var_8]     # (reload scale after loop)
   mov     dl, [eax]            # byte = (uint8)*p_frame
   shl     edx, 1Ch             # (sign extend low nibble, pt1)
   sar     edx, 1Ch             # (sign extend low nibble, pt2)
   imul    ecx, edx             # sample *= scale

   pop     dx                   # load hist2
   shl     edx, 10h             # (sign extend hist2, pt1)
   sar     edx, 10h             # (sign extend hist2, pt2)
   imul    edx, 3350h           # hist2 *= coef2
   sub     ecx, edx             # sample -= hist2

   pop     dx                   # ? save hist2 as hist1
   push    dx                   # load hist1
   shl     edx, 10h             # (sign extend hist1, pt1)
   sar     edx, 10h             # (sign extend hist2, pt1)  
   imul    edx, 7298h           # hist1 *= coef1
   add     ecx, edx             # sample += hist1
   sar     ecx, 0Eh             # sample >>= 14

   mov     [ebx], cl            # save sample, low byte
   inc     ebx                  # p_buffer += 1
   mov     [ebx], ch            # save sample, high byte
   inc     ebx                  # p_buffer += 1

   pop     dx                   # save hist1/2 and repeat for high nibble
   push    cx
   push    dx
   mov     ecx, [ebp+var_8]
   mov     dl, [eax]
   shl     edx, 18h
   sar     edx, 1Ch
   imul    ecx, edx
   inc     eax
   pop     dx
   shl     edx, 10h
   sar     edx, 10h
   imul    edx, 3350h
   sub     ecx, edx
   pop     dx
   push    dx
   shl     edx, 10h
   sar     edx, 10h
   imul    edx, 7298h
   add     ecx, edx
   sar     ecx, 0Eh
   mov     [ebx], cl
   inc     ebx
   mov     [ebx], ch
   inc     ebx
   pop     dx
   push    cx
   push    dx
   dec     [ebp+var_1]          
   jnz     loc_17B1E            #jump next byte
   
   pop     dx                   
   pop     dx
   pop     ebx
   mov     esp, ebp
   pop     ebp
   retn    8
sub_17AE0       endp
```