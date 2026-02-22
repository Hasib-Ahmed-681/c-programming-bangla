# 📘 অধ্যায় ১৭: কম্পাইলেশন ও বাইনারি (Compilation & Binary)

## কম্পাইলেশন প্রক্রিয়া — ৪টি ধাপ

C কোড থেকে এক্সিকিউটেবল ফাইল তৈরি হতে ৪টি ধাপ লাগে:

```
                        gcc hello.c -o hello
┌─────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────┐    ┌────────────┐
│ hello.c │ →  │ প্রিপ্রসেসর  │ →  │  কম্পাইলার   │ →  │অ্যাসেম্বলার│ →  │  লিংকার    │
│(সোর্স)  │    │  (cpp/gcc -E) │    │  (gcc -S)    │    │(gcc -c)  │    │ (gcc/ld)   │
└─────────┘    └──────┬───────┘    └──────┬───────┘    └────┬─────┘    └─────┬──────┘
                      │                   │                  │                │
                      ▼                   ▼                  ▼                ▼
                  hello.i             hello.s             hello.o          hello.exe
               (প্রিপ্রসেসড)        (অ্যাসেম্বলি)       (অবজেক্ট)       (এক্সিকিউটেবল)
```

---

## ধাপ ১: প্রিপ্রসেসিং

```bash
gcc -E hello.c -o hello.i
```

কী করে:
- `#include` → হেডার ফাইলের বিষয়বস্তু কপি করে
- `#define` → ম্যাক্রো রিপ্লেস করে
- `#ifdef` → কন্ডিশনাল কম্পাইলেশন প্রসেস করে
- কমেন্ট মুছে ফেলে

```c
// আগে (hello.c):
#include <stdio.h>
#define MSG "Hello"

int main() {
    printf(MSG);
}

// পরে (hello.i) — হাজার হাজার লাইন হবে!
// stdio.h এর সব কন্টেন্ট + ম্যাক্রো রিপ্লেসড
int main() {
    printf("Hello");
}
```

---

## ধাপ ২: কম্পাইলেশন (Assembly তৈরি)

```bash
gcc -S hello.c -o hello.s
```

C কোডকে **অ্যাসেম্বলি ভাষায়** রূপান্তর করে:

```asm
; hello.s (x86-64, সরলীকৃত)
    .text
    .globl main
main:
    push    rbp
    mov     rbp, rsp
    lea     rdi, [rip + .LC0]    ; "Hello" স্ট্রিংয়ের ঠিকানা
    call    printf               ; printf কল
    mov     eax, 0               ; return 0
    pop     rbp
    ret
.LC0:
    .string "Hello"
```

---

## ধাপ ৩: অ্যাসেম্বলিং (Object File তৈরি)

```bash
gcc -c hello.c -o hello.o
```

অ্যাসেম্বলি কোডকে **মেশিন কোডে (বাইনারি)** রূপান্তর করে। `.o` ফাইল মানুষ পড়তে পারে না — শুধু ০ এবং ১।

```bash
# অবজেক্ট ফাইলের বিষয়বস্তু দেখতে:
objdump -d hello.o
hexdump -C hello.o
```

---

## ধাপ ৪: লিংকিং (Executable তৈরি)

```bash
gcc hello.o -o hello
```

কী করে:
- সব `.o` ফাইল একত্র করে
- লাইব্রেরি ফাংশন (printf, scanf) যোগ করে
- মেমোরি অ্যাড্রেস নির্ধারণ করে
- এক্সিকিউটেবল ফাইল তৈরি করে

### স্ট্যাটিক vs ডায়নামিক লিংকিং:

```bash
# স্ট্যাটিক লিংকিং: লাইব্রেরি কোড exe-তে বসানো
gcc -static hello.c -o hello_static
# ফাইল সাইজ বড় হয়, কিন্তু নির্ভরশীলতা নেই

# ডায়নামিক লিংকিং (ডিফল্ট): শেয়ার্ড লাইব্রেরি ব্যবহার
gcc hello.c -o hello_dynamic
# ফাইল সাইজ ছোট, কিন্তু .dll/.so লাগবে

# নির্ভরশীলতা দেখতে:
ldd hello           # Linux
```

```
স্ট্যাটিক:                      ডায়নামিক:
┌──────────┐                   ┌──────────┐     ┌──────────┐
│ hello.exe│                   │ hello.exe│ ──→ │ libc.so  │
│          │                   │(ছোট)    │     │(শেয়ার্ড)  │
│ আপনার   │                   └──────────┘     └──────────┘
│ কোড     │                         │
│ + libc  │                         └──→ printf, scanf এখানে
│(সব বসানো)│
└──────────┘
```

---

## মাল্টি-ফাইল কম্পাইলেশন

```
project/
├── main.c
├── math_ops.c
├── math_ops.h
└── utils.c
```

```bash
# পদ্ধতি ১: সব একসাথে কম্পাইল
gcc main.c math_ops.c utils.c -o program

# পদ্ধতি ২: আলাদা আলাদা কম্পাইল, তারপর লিংক (বড় প্রজেক্টে ভালো)
gcc -c main.c -o main.o
gcc -c math_ops.c -o math_ops.o
gcc -c utils.c -o utils.o
gcc main.o math_ops.o utils.o -o program
# ✅ শুধু পরিবর্তিত ফাইল পুনরায় কম্পাইল করলেই হবে!
```

---

## Makefile

বড় প্রজেক্টে Makefile দিয়ে কম্পাইলেশন স্বয়ংক্রিয় করা হয়:

```makefile
# Makefile
CC = gcc
CFLAGS = -Wall -Wextra -g
TARGET = program
OBJECTS = main.o math_ops.o utils.o

# ডিফল্ট টার্গেট
$(TARGET): $(OBJECTS)
	$(CC) $(OBJECTS) -o $(TARGET)

# প্রতিটি .c থেকে .o তৈরি
main.o: main.c math_ops.h
	$(CC) $(CFLAGS) -c main.c

math_ops.o: math_ops.c math_ops.h
	$(CC) $(CFLAGS) -c math_ops.c

utils.o: utils.c
	$(CC) $(CFLAGS) -c utils.c

# পরিষ্কার করা
clean:
	rm -f $(OBJECTS) $(TARGET)
```

```bash
make          # বিল্ড করুন
make clean    # পরিষ্কার করুন
```

---

## GCC অপটিমাইজেশন ফ্ল্যাগ

```bash
# কোন অপটিমাইজেশন নেই (ডিবাগের জন্য)
gcc -O0 program.c -o program

# মৌলিক অপটিমাইজেশন
gcc -O1 program.c -o program

# মাঝারি অপটিমাইজেশন (সুপারিশ)
gcc -O2 program.c -o program

# সর্বোচ্চ অপটিমাইজেশন
gcc -O3 program.c -o program

# সাইজ অপটিমাইজেশন (ছোট ফাইল)
gcc -Os program.c -o program
```

---

## গুরুত্বপূর্ণ GCC ফ্ল্যাগ

```bash
# ওয়ার্নিং
gcc -Wall -Wextra -Werror program.c   # সব ওয়ার্নিং + এরর হিসেবে

# ডিবাগ তথ্য (GDB ব্যবহারের জন্য)
gcc -g program.c -o program

# C স্ট্যান্ডার্ড নির্দিষ্ট
gcc -std=c99 program.c
gcc -std=c11 program.c
gcc -std=c17 program.c

# লাইব্রেরি লিংক
gcc program.c -lm -o program          # math লাইব্রেরি
gcc program.c -lpthread -o program     # pthread লাইব্রেরি

# ইনক্লুড ও লাইব্রেরি পাথ
gcc -I/path/to/headers program.c
gcc -L/path/to/libs program.c -lmylib
```

---

## এক্সিকিউটেবল ফাইল ফরম্যাট

### Windows: PE (Portable Executable)
```
.exe ফাইল:
┌──────────────┐
│  PE হেডার    │ ← ফাইল তথ্য, এন্ট্রি পয়েন্ট
├──────────────┤
│  .text       │ ← মেশিন কোড (প্রোগ্রাম)
├──────────────┤
│  .data       │ ← ইনিশিয়ালাইজড ডেটা
├──────────────┤
│  .bss        │ ← আনইনিশিয়ালাইজড ডেটা
├──────────────┤
│  .rdata      │ ← কনস্ট্যান্ট/স্ট্রিং
└──────────────┘
```

### Linux: ELF (Executable and Linkable Format)
```bash
# ELF ফাইলের তথ্য দেখা
readelf -h program    # হেডার
readelf -S program    # সেকশন
file program          # ফাইল টাইপ
size program          # সেকশন সাইজ
```

---

## ডিবাগিং (GDB)

```bash
# ডিবাগ তথ্যসহ কম্পাইল
gcc -g program.c -o program

# GDB শুরু
gdb ./program

# GDB কমান্ড:
# break main        → main()-এ ব্রেকপয়েন্ট
# break 15          → ১৫ নম্বর লাইনে ব্রেকপয়েন্ট
# run               → প্রোগ্রাম চালানো
# next              → পরের লাইন (ফাংশনে ঢুকবে না)
# step              → পরের লাইন (ফাংশনে ঢুকবে)
# print x           → x-এর মান দেখা
# print *ptr        → পয়েন্টার ডিরেফারেন্স
# backtrace         → কল স্ট্যাক দেখা
# continue          → পরের ব্রেকপয়েন্ট পর্যন্ত চালানো
# quit              → বের হওয়া
```

---

## অনুশীলনী

1. একটি প্রোগ্রামের প্রতিটি কম্পাইলেশন ধাপ আলাদা করে চালান (.i, .s, .o দেখুন)
2. মাল্টি-ফাইল প্রজেক্ট তৈরি করুন ও Makefile লিখুন
3. বিভিন্ন অপটিমাইজেশন লেভেলে কম্পাইল করে সাইজ ও গতি তুলনা করুন
4. GDB ব্যবহার করে একটি বাগী প্রোগ্রাম ডিবাগ করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৮: অ্যাডভান্সড পয়েন্টার](../18-অ্যাডভান্সড-পয়েন্টার/)
