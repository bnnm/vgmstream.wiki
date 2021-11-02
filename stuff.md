```
FNC_002201d0:					# 
	lui		a1, $0028		# 002201d0:3c050028	a1=$00280000
	addiu		v0, a0, $ffe0		# 002201d4:2482ffe0	#minus -0x20 from a0 (0x53 "S" in "SONG".). v0=0x33
	addiu		a1, a1, $0a19		# 002201d8:24a50a19	#a1=0x00280A19(loc_00280a18.txt)
	addu		a1, a0, a1		# 002201dc:00852821	#add unsigned a1 + a0. a1=0x00280A6C
	lbu		v1, $0000(a1)		# 002201e0:90a30000	#load from 0x00280A6C. v1=0x00000001
	andi		v1, v1, $0002		# 002201e4:30630002	#AND v1 by 0x0002. v1=0
	jr		ra			# 002201e8:03e00008	#return
	movz		v0, a0, v1		# 002201ec:0083100a	#if v1=0, move a0 into v0


loc_00280a18:					# 
__00280a19:					# 
	addi		zero, at, $2000		# 00280a18:20202000	
	addi		zero, at, $2020		# 00280a1c:20202020	
	slti		t0, at, $2020		# 00280a20:28282020	
	addi		t0, at, $2828		# 00280a24:20282828	
	addi		zero, at, $2020		# 00280a28:20202020	
	addi		zero, at, $2020		# 00280a2c:20202020	
	addi		zero, at, $2020		# 00280a30:20202020	
	addi		zero, at, $2020		# 00280a34:20202020	
	beq		zero, s0, $00262abc	# 00280a38:10108820	
	beq		zero, s0, $00284a80	# 00280a3c:10101010	v "SN2D07_1"
	beq		zero, s0, $00284a84	# 00280a40:10101010	
	beq		zero, s0, $00284a88	# 00280a44:10101010	v __00284a88
	beq		zero, a0, $00281a64	# 00280a50:10040404	
	beq		zero, s0, $00284a98	# 00280a54:10101010	v __00284a98
	(cop0)		$01411010		# 00280a58:41411010	
	(cop0)		$01414141		# 00280a5c:41414141	
	(movci)		zero, t0, at		# 00280a60:01010101	
	(movci)		zero, t0, at		# 00280a64:01010101	
	(movci)		zero, t0, at		# 00280a68:01010101	
	(movci)		zero, t0, at		# 00280a6c:01010101	
	(movci)		zero, t0, at		# 00280a70:01010101	
	beq		zero, s0, $00284ab8	# 00280a74:10101010	v __00284ab8
	(cop0)		$02421010		# 00280a78:42421010	
	(cop0)		$02424242		# 00280a7c:42424242	
	srl		zero, v0, 8		# 00280a80:02020202	
	srl		zero, v0, 8		# 00280a84:02020202	
	srl		zero, v0, 8		# 00280a88:02020202	
	srl		zero, v0, 8		# 00280a8c:02020202	
	srl		zero, v0, 8		# 00280a90:02020202	
	beq		zero, s0, $00284ad8	# 00280a94:10101010	v __00284ad8
	add		zero, zero, zero	# 00280a98:00000020	


__0025ba60:					# 
	jal		$002201d0		# 0025ba60:0c088074	^ FNC_002201d0
	lb		a0, $0008(v0)		# 0025ba64:80440008	#a0=Loads song name (in this case, "SONG09.AWA")
	sll		v1, v0, 3		# 0025ba68:000218c0	#shift left logical v0 by 3. v1=00000298
	subu		v1, v1, v0		# 0025ba6c:00621823	#sub unsigned v0 - v1. v1=00000245
	addu		a0, s1, v1		# 0025ba70:02232021	#add unsigned v1 + s1 (s1=stream offset 0x003687C4 in RAM). a0=00368A09
	nor		v0, v0, zero		# 0025ba74:00401027	#NOR zero+v0. v0=FFFFFFAC
	andi		v1, v0, $00ff		# 0025ba78:304300ff	#AND v0. v1=000000AC
	lbu		v0, $0020(a0)		# 0025ba7c:90820020	#load from a0 + 0x00368A09 into v0. v0=0000002C (from 0x265 in SONG09)
	addiu		s3, s3, $0001		# 0025ba80:26730001	#add +1 to s3 (0x0). s3=1
	xor		v0, v0, v1		# 0025ba84:00431026	#XOR v1 + v0. v0=00000080
	sb		v0, $0020(a0)		# 0025ba88:a0820020	#store v0 to a0 (0x00368A09 + 20).
	nop					# 0025ba8c:00000000	
__0025ba90:					# 
	jal		$0021faa8		# 0025ba90:0c087eaa	^ strlen
	addiu		a0, s0, $0008		# 0025ba94:26040008	#SONG09.AWA text location
	slt		v0, s3, v0		# 0025ba98:0262102a	#set v0 (0xA) if v0 less than s3 (0x1). v0=0x1
	bne		v0, zero, $0025ba60	# 0025ba9c:1440fff0	^ __0025ba60
	addu		v0, s0, s3		# 0025baa0:02131021	#add unsigned s3 (0x00000001) + s0 (0x0035A050). v0=0035A051


//
It seems to grab a byte from loc_00280a18 based on a0 (002201dc in FNC_002201d0) 
a1 at 002201d8 points to loc_00280a18 (actually loads it one byte over 0x00280A19)
loc_00280a18 doesn't have any instructions btw, just bytes to load from in func_0x002201d0
it seems to be some type of seek table based on the filename of the song
```