```
* decode N frames, mono version (there is another for stereo, basically the same)
sub_26E02269
  arg_0           = dword ptr  8
  arg_4           = dword ptr  0Ch
  arg_8           = dword ptr  10h
 
  push    ebp                       #prepare procedure stuff
  mov     ebp, esp  
  push    ebp      
  push    esi      
  push    edi      
  push    edx      
  push    ecx      
  push    ebx      
  push    eax      
  mov     eax, [ebp+arg_8]          #prepare data pointer stuff
  mov     dword_26E071E0, eax
  mov     esi, [ebp+arg_4]          
  mov     edi, [ebp+arg_0]
 
 loc_26E02281:
  movzx   ecx, byte ptr [esi]       #header = load unsigned from frame
  inc     esi                       #*data += 1 //skip header
  mov     ebx, ecx                  #mode = header
  and     ebx, 4                    #mode &= 4 // 0 or 1, used below to select the function
  shr     ecx, 4                    #shift = header >>= 4
 
                                    #off_26E071D8[2] = { mode0, mode4 } function pointers
  add     ebx, offset off_26E071D8  #get function pointer +0/1 depending on mode
  call    dword ptr [ebx]           #enter function to process all frame nibbles
  dec     dword_26E071E0            #decrease num_frames, probably?
  jnz     short loc_26E02281        #keep processing frames
 
  pop     eax                       #clean procedure stuff
  pop     ebx
  pop     ecx
  pop     edx
  pop     edi
  pop     esi
  pop     ebp
  leave
  retn    0Ch
 sub_26E02269    endp
 
**************************************
 
* Parse left/mono frame, mode0
  (there is another function for right block, loading ch1 hist)
sub_26E022A8
  add     ecx, 2                 #shift += 2
  movsx   eax, word ptr [edi-4]  #hist1 = load signed ch0-hist1 from buffer
  shl     eax, 6                 #hist1 <<= 6
  movsx   edx, byte ptr [esi]    #byte = load signed nibbles
  and     edx, 0FFFFFFF0h        #sample = (byte & 0xFFFFFFF0) //get high nibble (signed)
  shl     edx, cl                #sample <<= (shift & 0xFF)
  add     eax, edx               #sample += hist1
  sar     eax, 6                 #sample >>= 6
  mov     [edi], ax              #write (int16)sample (cast instead of clamp16)
  add     edi, 4                 #move sample buffer pointer
 
                                 #implicit: hist1 = sample, still in eax
  shl     eax, 6                 #hist1 <<= 6
  movzx   edx, byte ptr [esi]    #byte = load unsigned nibbles
  and     edx, 0Fh               #sample = (byte & 0x0F) //get low nibble (unsigned)
  shl     edx, 4                 #sample <<= 4 //low nibble to high nibble
  movsx   edx, dl                #sample = (int8)sample //move and sign-extend 8b into itself
  shl     edx, cl                #sample <<= (shift & 0xFF)
  add     eax, edx               #sample += hist1
  sar     eax, 6                 #sample >>= 6
  mov     [edi], ax              #write (int16)sample (cast instead of clamp16)
  add     edi, 4                 #move sample buffer pointer
 
  ...                            #same for all other nibbles
 
**************************************
 
* Parse left/mono frame, mode4
  (there is another function for right block, loading ch1 hist)
sub_26E025E0
  add     ecx, 2                 #shift += 2
  movsx   eax, word ptr [edi-4]  #hist1 = load signed ch0-hist1 from buffer
  shl     eax, 7                 #hist1 <<= 7
  mov     ebx, eax               #(move hist1 around)
  movsx   eax, word ptr [edi-8]  #hist2 = load signed ch0-hist2 from buffer
  neg     eax                    #hist2 = -hist2
  shl     eax, 6                 #hist2 <<= 6
  movsx   edx, byte ptr [esi]    #byte = load signed nibbles
  and     edx, 0FFFFFFF0h        #sample = (byte & 0xFFFFFFF0) //get high nibble (signed)
  shl     edx, cl                #sample <<= (shift & 0xFF)
  add     eax, edx               #sample += hist2 //hist2 is negative here, thus sample - hist2
  adc     eax, ebx               #sample += hist1
  sar     eax, 6                 #sample >>= 6
  mov     [edi], ax              #write (int16)sample (cast instead of clamp16)
  add     edi, 4                 #move sample buffer pointer
 
                                 #implicit: hist1 = sample, still in eax
  shl     eax, 7                 #hist1 <<= 7
  mov     ebx, eax               #(move hist1 around)
  movsx   eax, word ptr [edi-8]  #hist2 = load signed ch0-hist2 from buffer
  neg     eax                    #hist2 = -hist2
  shl     eax, 6                 #hist2 <<= 6
  movzx   edx, byte ptr [esi]    #byte = load signed nibbles
  and     edx, 0Fh               #sample = (byte & 0x0F) //get low nibble (unsigned)
  shl     edx, 4                 #sample <<= 4 //low nibble to high nibble
  movsx   edx, dl                #sample = (int8)sample //move and sign-extend 8b into itself
  shl     edx, cl                #sample <<= (shift & 0xFF)
  add     eax, edx               #sample += hist2 //hist2 is negative here, thus sample - hist2
  adc     eax, ebx               #sample += hist1
  sar     eax, 6                 #sample >>= 6
  mov     [edi], ax              #write (int16)sample (cast instead of clamp16)
  add     edi, 4                 #move sample buffer pointer
 
  ...                            #same for all other nibbles
```