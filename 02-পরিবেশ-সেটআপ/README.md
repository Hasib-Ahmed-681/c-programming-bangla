# 📘 অধ্যায় ০২: পরিবেশ সেটআপ (Environment Setup)

## কম্পাইলার কী?

কম্পাইলার হলো একটি প্রোগ্রাম যা আপনার লেখা C কোড (সোর্স কোড) কে মেশিন কোডে (বাইনারি) রূপান্তর করে, যা কম্পিউটার বুঝতে পারে।

```
সোর্স কোড (.c) → কম্পাইলার → অবজেক্ট কোড (.o) → লিংকার → এক্সিকিউটেবল (.exe)
```

---

## Windows-এ সেটআপ

### পদ্ধতি ১: MinGW (GCC কম্পাইলার)

**ধাপ ১:** MinGW ডাউনলোড করুন
- https://www.mingw-w64.org/ থেকে ডাউনলোড করুন
- অথবা MSYS2 ইনস্টল করুন: https://www.msys2.org/

**ধাপ ২:** ইনস্টল করুন
```powershell
# MSYS2 ইনস্টল করার পরে MSYS2 টার্মিনালে:
pacman -S mingw-w64-x86_64-gcc
```

**ধাপ ৩:** PATH-এ যোগ করুন
```
C:\msys64\mingw64\bin
```
- System Properties → Environment Variables → Path → Edit → New → উপরের পাথ যোগ করুন

**ধাপ ৪:** ভেরিফাই করুন
```powershell
gcc --version
# আউটপুট: gcc (x86_64-posix-seh-rev0, Built by MinGW-W64 project) 13.x.x
```

### পদ্ধতি ২: Dev-C++ (সহজতম)

1. https://sourceforge.net/projects/orwelldevcpp/ থেকে ডাউনলোড করুন
2. ইনস্টল করুন — কম্পাইলার বিল্ট-ইন আছে
3. সরাসরি কোড লিখে কম্পাইল ও রান করুন

---

## Linux-এ সেটআপ

### Ubuntu/Debian:
```bash
# GCC ইনস্টল করুন
sudo apt update
sudo apt install gcc build-essential

# ভেরিফাই করুন
gcc --version
```

### Fedora/CentOS:
```bash
sudo dnf install gcc
```

### Arch Linux:
```bash
sudo pacman -S gcc
```

---

## macOS-এ সেটআপ

```bash
# Xcode কমান্ড লাইন টুলস ইনস্টল করুন
xcode-select --install

# অথবা Homebrew দিয়ে:
brew install gcc

# ভেরিফাই করুন
gcc --version
```

---

## VS Code সেটআপ (সবচেয়ে জনপ্রিয় এডিটর)

### ধাপ ১: VS Code ইনস্টল করুন
- https://code.visualstudio.com/ থেকে ডাউনলোড করুন

### ধাপ ২: C/C++ এক্সটেনশন ইনস্টল করুন
- VS Code খুলুন
- Extensions (Ctrl+Shift+X) এ যান
- "C/C++" সার্চ করুন (Microsoft এর এক্সটেনশন)
- Install বাটনে ক্লিক করুন

### ধাপ ৩: প্রথম প্রোগ্রাম লিখুন

একটি নতুন ফাইল তৈরি করুন: `hello.c`

```c
#include <stdio.h>

int main() {
    printf("আমার প্রথম C প্রোগ্রাম!\n");
    return 0;
}
```

### ধাপ ৪: কম্পাইল ও রান করুন

**টার্মিনাল থেকে:**
```bash
# কম্পাইল করুন
gcc hello.c -o hello

# রান করুন (Windows)
hello.exe

# রান করুন (Linux/macOS)
./hello
```

**আউটপুট:**
```
আমার প্রথম C প্রোগ্রাম!
```

---

## কম্পাইল প্রক্রিয়ার ধাপসমূহ

```
┌──────────────┐
│  hello.c     │  ← আপনার লেখা সোর্স কোড
│ (সোর্স কোড)  │
└──────┬───────┘
       │ ধাপ ১: প্রিপ্রসেসিং
       ▼
┌──────────────┐
│  hello.i     │  ← #include, #define প্রসেস করা
│ (প্রিপ্রসেসড) │
└──────┬───────┘
       │ ধাপ ২: কম্পাইলেশন
       ▼
┌──────────────┐
│  hello.s     │  ← অ্যাসেম্বলি কোডে রূপান্তর
│ (অ্যাসেম্বলি)│
└──────┬───────┘
       │ ধাপ ৩: অ্যাসেম্বলিং
       ▼
┌──────────────┐
│  hello.o     │  ← মেশিন কোডে রূপান্তর
│ (অবজেক্ট)    │
└──────┬───────┘
       │ ধাপ ৪: লিংকিং
       ▼
┌──────────────┐
│  hello.exe   │  ← চালানোর যোগ্য ফাইল
│ (এক্সিকিউটেবল)│
└──────────────┘
```

---

## প্রয়োজনীয় GCC কমান্ডসমূহ

```bash
# শুধু কম্পাইল (এক্সিকিউটেবল তৈরি)
gcc hello.c -o hello

# ওয়ার্নিং সহ কম্পাইল (সবসময় ব্যবহার করুন!)
gcc -Wall -Wextra hello.c -o hello

# ডিবাগ তথ্যসহ কম্পাইল
gcc -g hello.c -o hello

# শুধু প্রিপ্রসেস করুন
gcc -E hello.c -o hello.i

# শুধু অ্যাসেম্বলি কোড তৈরি করুন
gcc -S hello.c -o hello.s

# শুধু অবজেক্ট ফাইল তৈরি করুন
gcc -c hello.c -o hello.o

# অপটিমাইজেশন সহ কম্পাইল
gcc -O2 hello.c -o hello

# C স্ট্যান্ডার্ড নির্দিষ্ট করুন
gcc -std=c11 hello.c -o hello
```

---

## সাধারণ সমস্যা ও সমাধান

### সমস্যা ১: `gcc` কমান্ড পাওয়া যাচ্ছে না
```
'gcc' is not recognized as an internal or external command
```
**সমাধান:** PATH-এ GCC-এর পাথ যোগ করুন।

### সমস্যা ২: পারমিশন ডিনায়েড (Linux/macOS)
```bash
chmod +x hello  # এক্সিকিউটেবল পারমিশন দিন
```

### সমস্যা ৩: সিনট্যাক্স এরর
```
error: expected ';' before '}' token
```
**সমাধান:** প্রতিটি স্টেটমেন্টের শেষে সেমিকোলন (`;`) দিন।

---

## অনুশীলনী

1. GCC কম্পাইলার ইনস্টল করুন এবং `gcc --version` দিয়ে ভেরিফাই করুন
2. VS Code-এ C/C++ এক্সটেনশন ইনস্টল করুন
3. "Hello World" প্রোগ্রাম লিখে কম্পাইল ও রান করুন
4. আপনার নাম প্রিন্ট করে এমন একটি প্রোগ্রাম লিখুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ০৩: বেসিক সিনট্যাক্স](../03-বেসিক-সিনট্যাক্স/)
