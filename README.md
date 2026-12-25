# csapp-bomb-lab

## phase 1
**(gdb) disassemble phase_1**
```
   0x0000000000400ee0 <+0>:     sub    $0x8,%rsp
   0x0000000000400ee4 <+4>:     mov    $0x402400,%esi
   0x0000000000400ee9 <+9>:     call   0x401338 <strings_not_equal>
   0x0000000000400eee <+14>:    test   %eax,%eax
   0x0000000000400ef0 <+16>:    je     0x400ef7 <phase_1+23>
   0x0000000000400ef2 <+18>:    call   0x40143a <explode_bomb>
   0x0000000000400ef7 <+23>:    add    $0x8,%rsp
   0x0000000000400efb <+27>:    ret
```
**(gdb) disassemble strings_not_equal**

มีการนำ address 0x402400 ไปเก็บใน register เพื่อใช้เป็น argument ของฟังก์ชัน strings_not_equal ซึ่งถูกเรียกเป็นคำสั่งถัดไป -> ใช้เพื่อเพื่อเปรียบเทียบกับ input เพื่อตัดสินใจว่าจะข้ามคำสั่ง explode_bomb หรือไม่

**(gdb) x/s 0x402400** -> ได้ string ที่ใช้ตรวจสอบในฟังก์ชั่น strings_not_equal

**(gdb) break phase_1**  
**(gdb) break explode_bomb**

**(gdb) run** -> ป้อน input: Border relations with Canada have never been better. -> จะไม่เข้า breakpoint explode_bomb และแสดงผลลัพธ์: Phase 1 defused. How about the next one?

## phase 2
**(gdb) disassemble phase_2**
```
   0x0000000000400efc <+0>:     push   %rbp
   0x0000000000400efd <+1>:     push   %rbx
   0x0000000000400efe <+2>:     sub    $0x28,%rsp
   0x0000000000400f02 <+6>:     mov    %rsp,%rsi
   0x0000000000400f05 <+9>:     call   0x40145c <read_six_numbers>
```

มีการเรียกฟังก์ชัน read_six_numbers เพื่ออ่านตัวเลขจำนวน 6 ตัวและจัดเก็บลงใน stack ที่ address rsp
```
   0x0000000000400f0a <+14>:    cmpl   $0x1,(%rsp)
   0x0000000000400f0e <+18>:    je     0x400f30 <phase_2+52>
   0x0000000000400f10 <+20>:    call   0x40143a <explode_bomb>
```
ตรวจสอบว่าตัวเลขตัวแรกมีค่าเท่ากับ 1 หรือไม่ หากไม่เท่าจะเรียก explode_bomb
```
   0x0000000000400f15 <+25>:    jmp    0x400f30 <phase_2+52>
```
(loop)
```
   0x0000000000400f17 <+27>:    mov    -0x4(%rbx),%eax -> i-1
   0x0000000000400f1a <+30>:    add    %eax,%eax -> เลขมีค่าเป็น 2 เท่าของตัวก่อนหน้า
   0x0000000000400f1c <+32>:    cmp    %eax,(%rbx)
   0x0000000000400f1e <+34>:    je     0x400f25 <phase_2+41>
   0x0000000000400f20 <+36>:    call   0x40143a <explode_bomb>
   0x0000000000400f25 <+41>:    add    $0x4,%rbx -> i = i+1
   0x0000000000400f29 <+45>:    cmp    %rbp,%rbx -> อ่านตัวเลขครบทั้ง 6 ตัวหรือยัง
   0x0000000000400f2c <+48>:    jne    0x400f17 <phase_2+27>
   0x0000000000400f2e <+50>:    jmp    0x400f3c <phase_2+64>
   0x0000000000400f30 <+52>:    lea    0x4(%rsp),%rbx -> เริ่มที่เลขตัวที่ 2 (i = 1)
   0x0000000000400f35 <+57>:    lea    0x18(%rsp),%rbp -> address ที่ถัดจากเลขตัวที่ 6
   0x0000000000400f3a <+62>:    jmp    0x400f17 <phase_2+27>
```
(loop) ได้ว่า input ต้องเริ่มต้นด้วย 1 และตัวเลขแต่ละตัวต้องมีค่าเป็น 2 เท่าของตัวก่อนหน้า: 1 2 4 8 16 32
```
   0x0000000000400f3c <+64>:    add    $0x28,%rsp
   0x0000000000400f40 <+68>:    pop    %rbx
   0x0000000000400f41 <+69>:    pop    %rbp
   0x0000000000400f42 <+70>:    ret
```
**(gdb) disassemble read_six_numbers**  
**(gdb) x/s 0x4025c3** -> จาก mov $0x4025c3,%esi ที่จะส่งให้ sscanf, ได้ format input: %d %d %d %d %d %d

**(gdb) break phase_2**  
**(gdb) break explode_bomb**

**(gdb) run** (skip phase 1 part) -> ป้อน input: 1 2 4 8 16 32 -> จะไม่เข้า breakpoint explode_bomb และแสดงผลลัพธ์: That's number 2.  Keep going!

## phase 3
**(gdb) disassemble phase_3**
```
   0x0000000000400f43 <+0>:     sub    $0x18,%rsp
   0x0000000000400f47 <+4>:     lea    0xc(%rsp),%rcx -> input สำหรับ %d 2
   0x0000000000400f4c <+9>:     lea    0x8(%rsp),%rdx -> input สำหรับ %d 1
   0x0000000000400f51 <+14>:    mov    $0x4025cf,%esi
   0x0000000000400f56 <+19>:    mov    $0x0,%eax
   0x0000000000400f5b <+24>:    call   0x400bf0 <__isoc99_sscanf@plt>
   0x0000000000400f60 <+29>:    cmp    $0x1,%eax -> ถ้ารับ input < 2 จะ explode_bomb
   0x0000000000400f63 <+32>:    jg     0x400f6a <phase_3+39>
   0x0000000000400f65 <+34>:    call   0x40143a <explode_bomb>
```
โปรแกรมรับ input เป็นตัวเลข 2 ค่า
```
   0x0000000000400f6a <+39>:    cmpl   $0x7,0x8(%rsp)
   0x0000000000400f6f <+44>:    ja     0x400fad <phase_3+106>
```
0x8(%rsp) [input1] อยู่ในช่วง 0-7 หรือไม่ ถ้าไม่อยู่ในช่วงจะ explode_bomb
```
   0x0000000000400f71 <+46>:    mov    0x8(%rsp),%eax
   0x0000000000400f75 <+50>:    jmp    *0x402470(,%rax,8)
```
ใช้ input1 เป็น index เลือก address จาก array ที่ตำแหน่ง 0x402470 (8 bytes) เพื่อ jmp
```
   0x0000000000400f7c <+57>:    mov    $0xcf,%eax -> index 0 [207]
   0x0000000000400f81 <+62>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f83 <+64>:    mov    $0x2c3,%eax -> index 2 [...]
   0x0000000000400f88 <+69>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f8a <+71>:    mov    $0x100,%eax -> index 3 [...]
   0x0000000000400f8f <+76>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f91 <+78>:    mov    $0x185,%eax -> index 4 [...]
   0x0000000000400f96 <+83>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f98 <+85>:    mov    $0xce,%eax -> index 5 [...]
   0x0000000000400f9d <+90>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400f9f <+92>:    mov    $0x2aa,%eax -> index 6 [...]
   0x0000000000400fa4 <+97>:    jmp    0x400fbe <phase_3+123>
   0x0000000000400fa6 <+99>:    mov    $0x147,%eax -> index 7 [...]
   0x0000000000400fab <+104>:   jmp    0x400fbe <phase_3+123>
   0x0000000000400fad <+106>:   call   0x40143a <explode_bomb>
   0x0000000000400fb2 <+111>:   mov    $0x0,%eax -> ?
   0x0000000000400fb7 <+116>:   jmp    0x400fbe <phase_3+123>
   0x0000000000400fb9 <+118>:   mov    $0x137,%eax -> index 1 [...]
```
กำหนดค่าลงใน eax (but 0x0000000000400fb2 <+111>:   mov    $0x0,%eax ???)
```
   0x0000000000400fbe <+123>:   cmp    0xc(%rsp),%eax -> ถ้าค่าที่ได้จาก array[input1] != input2 จะเรียกฟังก์ชั่น explode_bomb
   0x0000000000400fc2 <+127>:   je     0x400fc9 <phase_3+134>
   0x0000000000400fc4 <+129>:   call   0x40143a <explode_bomb>
   0x0000000000400fc9 <+134>:   add    $0x18,%rsp
   0x0000000000400fcd <+138>:   ret
```
**(gdb) x/s 0x4025cf** -> จาก mov $0x4025cf,%esi ที่จะส่งให้ sscanf, ได้ format input: %d %d  
**(gdb) x/8gx 0x402470** -> อ่าน address ทั้ง 8 ค่าที่จะใช้ในการ jmp ได้:
```
0x402470:       0x0000000000400f7c      0x0000000000400fb9
0x402480:       0x0000000000400f83      0x0000000000400f8a
0x402490:       0x0000000000400f91      0x0000000000400f98
0x4024a0:       0x0000000000400f9f      0x0000000000400fa6
```
**(gdb) break phase_3**  
**(gdb) break explode_bomb**

**(gdb) run** (skip phase 1&2 parts) -> ป้อน input: 0 207 (เลือกจากคำสั่งที่กำหนดค่าลงใน eax โดยแปลงให้เป็นเลขฐาน 10) -> จะไม่เข้า breakpoint explode_bomb และแสดงผลลัพธ์: Halfway there!

## phase 4
**(gdb) disassemble phase_4**
```
   0x000000000040100c <+0>:     sub    $0x18,%rsp
   0x0000000000401010 <+4>:     lea    0xc(%rsp),%rcx -> input สำหรับ %d 2
   0x0000000000401015 <+9>:     lea    0x8(%rsp),%rdx -> input สำหรับ %d 1
   0x000000000040101a <+14>:    mov    $0x4025cf,%esi
   0x000000000040101f <+19>:    mov    $0x0,%eax
   0x0000000000401024 <+24>:    call   0x400bf0 <__isoc99_sscanf@plt>
   0x0000000000401029 <+29>:    cmp    $0x2,%eax  -> ถ้ารับ input != 2 จะ explode_bomb
   0x000000000040102c <+32>:    jne    0x401035 <phase_4+41>
```
โปรแกรมรับ input เป็นตัวเลข 2 ค่า
```
   0x000000000040102e <+34>:    cmpl   $0xe,0x8(%rsp)
   0x0000000000401033 <+39>:    jbe    0x40103a <phase_4+46>
   0x0000000000401035 <+41>:    call   0x40143a <explode_bomb>
```
0x8(%rsp) [input1] อยู่ในช่วง 0-14 หรือไม่ ถ้าไม่อยู่ในช่วงจะ explode_bomb
```
   0x000000000040103a <+46>:    mov    $0xe,%edx -> argument 3 ไป func4 [14]
   0x000000000040103f <+51>:    mov    $0x0,%esi -> argument 2 ไป func4 [0]
   0x0000000000401044 <+56>:    mov    0x8(%rsp),%edi -> argument 1 ไป func4 [input1]
   0x0000000000401048 <+60>:    call   0x400fce <func4>
   0x000000000040104d <+65>:    test   %eax,%eax
   0x000000000040104f <+67>:    jne    0x401058 <phase_4+76>
```
ถ้า func4 คืนค่าที่ไม่เท่ากับ 0 จะเรียก explode_bomb -> จาก func4 จะ ret ไม่เท่ากับ 0 ก็ต่อเมื่อเรียก func4 แล้วค่ากึ่งกลางของช่วงที่ส่งไป >= input1 -> ได้ว่า input1 ที่เป็นไปได้คือ 0, 1, 3, 7
```
   0x0000000000401051 <+69>:    cmpl   $0x0,0xc(%rsp)
   0x0000000000401056 <+74>:    je     0x40105d <phase_4+81>
   0x0000000000401058 <+76>:    call   0x40143a <explode_bomb>
```
ถ้า input2 ไม่เท่ากับ 0 จะเรียก explode_bomb
```
   0x000000000040105d <+81>:    add    $0x18,%rsp
   0x0000000000401061 <+85>:    ret
```
**(gdb) disassemble func4**
```
   0x0000000000400fce <+0>:     sub    $0x8,%rsp
   0x0000000000400fd2 <+4>:     mov    %edx,%eax
   0x0000000000400fd4 <+6>:     sub    %esi,%eax
   0x0000000000400fd6 <+8>:     mov    %eax,%ecx
   0x0000000000400fd8 <+10>:    shr    $0x1f,%ecx
   0x0000000000400fdb <+13>:    add    %ecx,%eax
   0x0000000000400fdd <+15>:    sar    $1,%eax
   0x0000000000400fdf <+17>:    lea    (%rax,%rsi,1),%ecx
```
คำนวณค่ากึ่งกลางของช่วง 0-14 จาก esi, edx -> ecx [7]
```
   0x0000000000400fe2 <+20>:    cmp    %edi,%ecx
   0x0000000000400fe4 <+22>:    jle    0x400ff2 <func4+36>
```
ตรวจสอบว่าค่ากึ่งกลาง <= input1 หรือไม่
```
   0x0000000000400fe6 <+24>:    lea    -0x1(%rcx),%edx
   0x0000000000400fe9 <+27>:    call   0x400fce <func4>
   0x0000000000400fee <+32>:    add    %eax,%eax
   0x0000000000400ff0 <+34>:    jmp    0x401007 <func4+57>
```
mid > input1 -> recursive เรียก func4 -> ret 2 * func4(input1, low, mid - 1)
```
   0x0000000000400ff2 <+36>:    mov    $0x0,%eax
   0x0000000000400ff7 <+41>:    cmp    %edi,%ecx
   0x0000000000400ff9 <+43>:    jge    0x401007 <func4+57>
```
mid = input1 -> ret 0
```
   0x0000000000400ffb <+45>:    lea    0x1(%rcx),%esi
   0x0000000000400ffe <+48>:    call   0x400fce <func4>
   0x0000000000401003 <+53>:    lea    0x1(%rax,%rax,1),%eax
```
mid < input1 -> recursive เรียก func4 -> ret 2 * func4(input1, mid + 1, high) + 1
```
   0x0000000000401007 <+57>:    add    $0x8,%rsp
   0x000000000040100b <+61>:    ret
```
**(gdb) x/s 0x4025cf** -> จาก mov $0x4025cf,%esi ที่จะส่งให้ sscanf, ได้ format input: %d %d

**(gdb) break phase_4**  
**(gdb) break explode_bomb**

**(gdb) run** (skip phase 1-3) -> ป้อน input: 0 or 1 or 3 or 7 -> จะไม่เข้า breakpoint explode_bomb และแสดงผลลัพธ์: So you got that one.  Try this one.

## phase 5
**(gdb) disassemble phase_5**
```
   0x0000000000401062 <+0>:     push   %rbx
   0x0000000000401063 <+1>:     sub    $0x20,%rsp
   0x0000000000401067 <+5>:     mov    %rdi,%rbx
   0x000000000040106a <+8>:     mov    %fs:0x28,%rax
   0x0000000000401073 <+17>:    mov    %rax,0x18(%rsp) -> เก็บ stack canary
   0x0000000000401078 <+22>:    xor    %eax,%eax
   0x000000000040107a <+24>:    call   0x40131b <string_length>
   0x000000000040107f <+29>:    cmp    $0x6,%eax
   0x0000000000401082 <+32>:    je     0x4010d2 <phase_5+112>
   0x0000000000401084 <+34>:    call   0x40143a <explode_bomb>
   0x0000000000401089 <+39>:    jmp    0x4010d2 <phase_5+112> -> ?
```
(loop) รับ input เป็น string ถ้า string_length ไม่เท่ากับ 6 จะเรียก explode_bomb
```
   0x000000000040108b <+41>:    movzbl (%rbx,%rax,1),%ecx
   0x000000000040108f <+45>:    mov    %cl,(%rsp)
   0x0000000000401092 <+48>:    mov    (%rsp),%rdx
   0x0000000000401096 <+52>:    and    $0xf,%edx
   0x0000000000401099 <+55>:    movzbl 0x4024b0(%rdx),%edx
```
อ่านตัวอักษรที่ได้มากจาก array ที่ address 0x4024b0[rdx] <- 4 bits ล่างของรหัส ASCII ที่ได้จาก input string rbx[rax]
```
   0x00000000004010a0 <+62>:    mov    %dl,0x10(%rsp,%rax,1)
   0x00000000004010a4 <+66>:    add    $0x1,%rax -> i = i + 1
   0x00000000004010a8 <+70>:    cmp    $0x6,%rax 
   0x00000000004010ac <+74>:    jne    0x40108b <phase_5+41>
   0x00000000004010ae <+76>:    movb   $0x0,0x16(%rsp)
```
(loop) นำตัวอักษรที่อ่านได้จาก array ไปเก็บใน string ใหม่บน stack จนครบ 6 ตัว แล้วปิดด้วย \0
```
   0x00000000004010b3 <+81>:    mov    $0x40245e,%esi string ไว้เทียบ
   0x00000000004010b8 <+86>:    lea    0x10(%rsp),%rdi -> address string ใหม่
   0x00000000004010bd <+91>:    call   0x401338 <strings_not_equal>
   0x00000000004010c2 <+96>:    test   %eax,%eax
   0x00000000004010c4 <+98>:    je     0x4010d9 <phase_5+119>
   0x00000000004010c6 <+100>:   call   0x40143a <explode_bomb>
   0x00000000004010cb <+105>:   nopl   0x0(%rax,%rax,1)
   0x00000000004010d0 <+110>:   jmp    0x4010d9 <phase_5+119>
```
นำ string ที่แปลงแล้วไปเทียบกับ string ที่ address 0x40245e ถ้าไม่ตรงกันจะเรียก explode_bomb
```
   0x00000000004010d2 <+112>:   mov    $0x0,%eax
   0x00000000004010d7 <+117>:   jmp    0x40108b <phase_5+41>
   0x00000000004010d9 <+119>:   mov    0x18(%rsp),%rax
   0x00000000004010de <+124>:   xor    %fs:0x28,%rax
   0x00000000004010e7 <+133>:   je     0x4010ee <phase_5+140> -> ตรวจสอบ stack canary ว่ายังตรงกันไหม (string ที่เก็บไม่ overflow มาถึง address ที่ 0x18 ของพื้นที่ที่จองไว้)
   0x00000000004010e9 <+135>:   call   0x400b30 <__stack_chk_fail@plt>
   0x00000000004010ee <+140>:   add    $0x20,%rsp
   0x00000000004010f2 <+144>:   pop    %rbx
   0x00000000004010f3 <+145>:   ret
```
**(gdb) x/s 0x4025cf** -> จาก mov $0x4025cf,%esi ที่จะส่งให้ sscanf, ได้ format input: %d %d  
**(gdb) x/s 0x4024b0** -> จาก movzbl 0x4024b0(%rdx),%edx -> array: maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you? -index 4 bits-> maduiersnfotvbyl  
**(gdb) x/s 0x40245e** -> จาก mov $0x40245e,%esi ที่จะส่งให้ strings_not_equal, ได้ string: flyers <-map[maduiersnfotvbyl]- 0x9 0xf 0xe 0x5 0x6 0x7 <-ASCII- ionefg

**(gdb) break phase_5**  
**(gdb) break explode_bomb**

**(gdb) run** (skip phase 1-4) -> ป้อน input: ionefg -> จะไม่เข้า breakpoint explode_bomb และแสดงผลลัพธ์: Good work!  On to the next....

## phase 6
**(gdb) disassemble phase_6**
```
   0x00000000004010f4 <+0>:     push   %r14
   0x00000000004010f6 <+2>:     push   %r13
   0x00000000004010f8 <+4>:     push   %r12
   0x00000000004010fa <+6>:     push   %rbp
   0x00000000004010fb <+7>:     push   %rbx
   0x00000000004010fc <+8>:     sub    $0x50,%rsp
   0x0000000000401100 <+12>:    mov    %rsp,%r13
   0x0000000000401103 <+15>:    mov    %rsp,%rsi
   0x0000000000401106 <+18>:    call   0x40145c <read_six_numbers>
```
มีการเรียกฟังก์ชัน read_six_numbers เพื่ออ่านตัวเลขจำนวน 6 ตัวและจัดเก็บลงใน stack ที่ address rsp
``
   0x000000000040110b <+23>:    mov    %rsp,%r14
   0x000000000040110e <+26>:    mov    $0x0,%r12d -> i = 0
``
(loop 1) i = 0; i != 6; ++i
```
   0x0000000000401114 <+32>:    mov    %r13,%rbp
   0x0000000000401117 <+35>:    mov    0x0(%r13),%eax
   0x000000000040111b <+39>:    sub    $0x1,%eax
   0x000000000040111e <+42>:    cmp    $0x5,%eax
   0x0000000000401121 <+45>:    jbe    0x401128 <phase_6+52> -> ถ้า input[i] อยู่นอกช่วง 1 - 6 จะเรียก explode_bomb
   0x0000000000401123 <+47>:    call   0x40143a <explode_bomb>
   0x0000000000401128 <+52>:    add    $0x1,%r12d
   0x000000000040112c <+56>:    cmp    $0x6,%r12d
   0x0000000000401130 <+60>:    je     0x401153 <phase_6+95>
   0x0000000000401132 <+62>:    mov    %r12d,%ebx
```
(loop 2) j = i; j <= 5; ++j
```
   0x0000000000401135 <+65>:    movslq %ebx,%rax
   0x0000000000401138 <+68>:    mov    (%rsp,%rax,4),%eax
   0x000000000040113b <+71>:    cmp    %eax,0x0(%rbp) -> input[i] = input[j] หรือไม่
   0x000000000040113e <+74>:    jne    0x401145 <phase_6+81> -> เรียก explode_bomb ถ้าเจอตัวซ้ำ
   0x0000000000401140 <+76>:    call   0x40143a <explode_bomb>
   0x0000000000401145 <+81>:    add    $0x1,%ebx
   0x0000000000401148 <+84>:    cmp    $0x5,%ebx
   0x000000000040114b <+87>:    jle    0x401135 <phase_6+65>
```
(loop 2)
```
   0x000000000040114d <+89>:    add    $0x4,%r13
   0x0000000000401151 <+93>:    jmp    0x401114 <phase_6+32>
```
(loop 1)

(loop 3)
```
   0x0000000000401153 <+95>:    lea    0x18(%rsp),%rsi -> address ถัดจาก input ตัวที่ 5
   0x0000000000401158 <+100>:   mov    %r14,%rax
   0x000000000040115b <+103>:   mov    $0x7,%ecx
   0x0000000000401160 <+108>:   mov    %ecx,%edx -> 7
   0x0000000000401162 <+110>:   sub    (%rax),%edx
   0x0000000000401164 <+112>:   mov    %edx,(%rax) -> input[i] = 7 - input[i]
   0x0000000000401166 <+114>:   add    $0x4,%rax -> input ตัวถัดไป
   0x000000000040116a <+118>:   cmp    %rsi,%rax
   0x000000000040116d <+121>:   jne    0x401160 <phase_6+108>
```
(loop 3)

(loop 4)
```
   0x000000000040116f <+123>:   mov    $0x0,%esi
   0x0000000000401174 <+128>:   jmp    0x401197 <phase_6+163>
   0x0000000000401176 <+130>:   mov    0x8(%rdx),%rdx -> next pointer (input[i] - 1 ครั้ง)
   0x000000000040117a <+134>:   add    $0x1,%eax -> eax อย่างน้อย 2
   0x000000000040117d <+137>:   cmp    %ecx,%eax
   0x000000000040117f <+139>:   jne    0x401176 <phase_6+130> -> จนกว่า input[i] = eax
   0x0000000000401181 <+141>:   jmp    0x401188 <phase_6+148>

   0x0000000000401183 <+143>:   mov    $0x6032d0,%edx -> input[i] = 1 only, เก็บ address ของ node 001
   0x0000000000401188 <+148>:   mov    %rdx,0x20(%rsp,%rsi,2) -> array ที่ 0x20 เก็บค่า pointer
   0x000000000040118d <+153>:   add    $0x4,%rsi
   0x0000000000401191 <+157>:   cmp    $0x18,%rsi
   0x0000000000401195 <+161>:   je     0x4011ab <phase_6+183> -> END (i > 5)
   0x0000000000401197 <+163>:   mov    (%rsp,%rsi,1),%ecx -> store input[i]
   0x000000000040119a <+166>:   cmp    $0x1,%ecx -> input[i] > 1 -> eax = 1
   0x000000000040119d <+169>:   jle    0x401183 <phase_6+143>

   0x000000000040119f <+171>:   mov    $0x1,%eax
   0x00000000004011a4 <+176>:   mov    $0x6032d0,%edx -> เก็บ address ของ node 001
   0x00000000004011a9 <+181>:   jmp    0x401176 <phase_6+130>
```
(loop 4) array[i] = pointer of node[input[i]]
```
   0x00000000004011ab <+183>:   mov    0x20(%rsp),%rbx -> array[0]
   0x00000000004011b0 <+188>:   lea    0x28(%rsp),%rax -> address of array[1]
   0x00000000004011b5 <+193>:   lea    0x50(%rsp),%rsi -> address ถัดจาก array ตัวสุดท้าย
   0x00000000004011ba <+198>:   mov    %rbx,%rcx
```
(loop 5)
```
   0x00000000004011bd <+201>:   mov    (%rax),%rdx
   0x00000000004011c0 <+204>:   mov    %rdx,0x8(%rcx) -> link node
   0x00000000004011c4 <+208>:   add    $0x8,%rax
   0x00000000004011c8 <+212>:   cmp    %rsi,%rax
   0x00000000004011cb <+215>:   je     0x4011d2 <phase_6+222>
   0x00000000004011cd <+217>:   mov    %rdx,%rcx -> next pointer
   0x00000000004011d0 <+220>:   jmp    0x4011bd <phase_6+201>
   0x00000000004011d2 <+222>:   movq   $0x0,0x8(%rdx)
```   
(loop 5) เชื่อม node ใหม่ตามลำดับใน array
```
   0x00000000004011da <+230>:   mov    $0x5,%ebp
```
(loop 6)
```
   0x00000000004011df <+235>:   mov    0x8(%rbx),%rax
   0x00000000004011e3 <+239>:   mov    (%rax),%eax
   0x00000000004011e5 <+241>:   cmp    %eax,(%rbx)
   0x00000000004011e7 <+243>:   jge    0x4011ee <phase_6+250> -> node ต้องเรียงลำดับจากมากไปน้อย ไม่งั้นเรียก explode_bomb
   0x00000000004011e9 <+245>:   call   0x40143a <explode_bomb>
   0x00000000004011ee <+250>:   mov    0x8(%rbx),%rbx
   0x00000000004011f2 <+254>:   sub    $0x1,%ebp
   0x00000000004011f5 <+257>:   jne    0x4011df <phase_6+235> -> เลื่อน node ครบ 6 ตัว
```
(loop 6)
```
   0x00000000004011f7 <+259>:   add    $0x50,%rsp
   0x00000000004011fb <+263>:   pop    %rbx
   0x00000000004011fc <+264>:   pop    %rbp
   0x00000000004011fd <+265>:   pop    %r12
   0x00000000004011ff <+267>:   pop    %r13
   0x0000000000401201 <+269>:   pop    %r14
   0x0000000000401203 <+271>:   ret
```
**(gdb) x/24x 0x6032d0**
```
0x6032d0 <node1>:       0x0000014c      0x00000001      0x006032e0      0x00000000
0x6032e0 <node2>:       0x000000a8      0x00000002      0x006032f0      0x00000000
0x6032f0 <node3>:       0x0000039c      0x00000003      0x00603300      0x00000000
0x603300 <node4>:       0x000002b3      0x00000004      0x00603310      0x00000000
0x603310 <node5>:       0x000001dd      0x00000005      0x00603320      0x00000000
0x603320 <node6>:       0x000001bb      0x00000006      0x00000000      0x00000000
                             |               |               |
                             v               v               v
                           value           index?       next pointer
```
จากเงื่อนไข (loop 4&6) ได้ว่า address ต้องเรียงค่าตาม value ของ node จากมากไปน้อยได้เป็น 3 4 5 6 1 2
จาก (loop 3) ได้ว่า input[i] = 7 - input[i] ดังนั้น input ตั้งต้นคือ 4 3 2 1 6 5

**(gdb) break phase_6**  
**(gdb) break explode_bomb**

**(gdb) run** (skip phase 1-5) -> ป้อน input: 4 3 2 1 6 5 -> จะไม่เข้า breakpoint explode_bomb และแสดงผลลัพธ์: Congratulations! You've defused the bomb!

# all answer
Border relations with Canada have never been better.  
1 2 4 8 16 32  
0 207  
0 0  
ionefg  
4 3 2 1 6 5