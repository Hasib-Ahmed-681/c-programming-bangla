# 📘 অধ্যায় ১৬: বিটওয়াইজ অপারেশন (Bitwise Operations)

## বাইনারি সংখ্যা পদ্ধতি

কম্পিউটার সব ডেটা **বাইনারি** (০ এবং ১) তে সংরক্ষণ করে।

```
দশমিক → বাইনারি (৮-বিট):
   0 → 0000 0000
   1 → 0000 0001
   5 → 0000 0101
  10 → 0000 1010
  42 → 0010 1010
 127 → 0111 1111
 255 → 1111 1111

রূপান্তর সূত্র (বাইনারি → দশমিক):
0010 1010 = 0×2⁷ + 0×2⁶ + 1×2⁵ + 0×2⁴ + 1×2³ + 0×2² + 1×2¹ + 0×2⁰
          = 0 + 0 + 32 + 0 + 8 + 0 + 2 + 0
          = 42
```

---

## বাইনারি/অক্টাল/হেক্সাডেসিমাল

```c
#include <stdio.h>

int main() {
    int decimal = 42;
    int binary = 0b00101010;      // বাইনারি (C23/GCC এক্সটেনশন)
    int octal = 052;              // অক্টাল (0 দিয়ে শুরু)
    int hex = 0x2A;               // হেক্সাডেসিমাল (0x দিয়ে শুরু)
    
    printf("দশমিক:         %d\n", decimal);   // 42
    printf("অক্টাল:        %o\n", decimal);   // 52
    printf("হেক্সাডেসিমাল: %x\n", decimal);   // 2a
    printf("হেক্স (বড়):    %X\n", decimal);   // 2A
    
    // সব একই মান!
    printf("\n%d == %d == %d == %d\n", decimal, binary, octal, hex);
    
    return 0;
}
```

---

## বাইনারি প্রিন্ট ফাংশন

```c
#include <stdio.h>

void printBinary(unsigned int num, int bits) {
    for (int i = bits - 1; i >= 0; i--) {
        printf("%d", (num >> i) & 1);
        if (i % 4 == 0 && i > 0) printf(" ");
    }
}

int main() {
    unsigned char values[] = {0, 1, 5, 10, 42, 127, 255};
    int count = sizeof(values) / sizeof(values[0]);
    
    printf("দশমিক  বাইনারি (৮-বিট)\n");
    printf("══════════════════════\n");
    for (int i = 0; i < count; i++) {
        printf("%5d   ", values[i]);
        printBinary(values[i], 8);
        printf("\n");
    }
    
    return 0;
}
```

---

## বিটওয়াইজ অপারেটর বিস্তারিত

### AND (&) — দুটি বিটই ১ হলে ১

```c
#include <stdio.h>

int main() {
    unsigned char a = 0b11001010;  // 202
    unsigned char b = 0b10110110;  // 182
    unsigned char c = a & b;       // AND
    
    /*
      1100 1010  (202)
    & 1011 0110  (182)
    ─────────────
      1000 0010  (130)
    */
    printf("%d & %d = %d\n", a, b, c);  // 130
    
    // ব্যবহার: নির্দিষ্ট বিট চেক করা
    int num = 42;                  // 0010 1010
    if (num & 1) {
        printf("%d বিজোড়\n", num);
    } else {
        printf("%d জোড়\n", num);  // শেষ বিট 0 = জোড়
    }
    
    return 0;
}
```

### OR (|) — যেকোনো বিট ১ হলে ১

```c
#include <stdio.h>

int main() {
    unsigned char a = 0b11001010;
    unsigned char b = 0b10110110;
    unsigned char c = a | b;
    
    /*
      1100 1010
    | 1011 0110
    ─────────────
      1111 1110  (254)
    */
    printf("%d | %d = %d\n", a, b, c);  // 254
    
    // ব্যবহার: নির্দিষ্ট বিট সেট (১) করা
    int flags = 0b0000;
    flags = flags | 0b0100;  // ৩য় বিট সেট
    printf("flags = %d\n", flags);  // 4
    
    return 0;
}
```

### XOR (^) — বিট আলাদা হলে ১

```c
#include <stdio.h>

int main() {
    unsigned char a = 0b11001010;
    unsigned char b = 0b10110110;
    unsigned char c = a ^ b;
    
    /*
      1100 1010
    ^ 1011 0110
    ─────────────
      0111 1100  (124)
    */
    printf("%d ^ %d = %d\n", a, b, c);  // 124
    
    // ব্যবহার ১: তৃতীয় ভেরিয়েবল ছাড়া swap
    int x = 5, y = 10;
    printf("Swap আগে: x=%d, y=%d\n", x, y);
    x = x ^ y;
    y = x ^ y;
    x = x ^ y;
    printf("Swap পরে: x=%d, y=%d\n", x, y);
    
    // ব্যবহার ২: নির্দিষ্ট বিট টগল করা
    int flag = 0b1010;
    flag = flag ^ 0b0110;  // ২য় ও ৩য় বিট টগল
    printf("টগল: %d\n", flag);  // 0b1100 = 12
    
    // ব্যবহার ৩: XOR দিয়ে সাধারণ এনক্রিপশন
    char msg = 'A';         // 65
    char key = 42;
    char encrypted = msg ^ key;   // এনক্রিপ্ট
    char decrypted = encrypted ^ key;  // ডিক্রিপ্ট
    printf("মূল: %c, এনক্রিপ্ট: %d, ডিক্রিপ্ট: %c\n", 
           msg, encrypted, decrypted);
    
    return 0;
}
```

### NOT (~) — সব বিট উল্টো

```c
#include <stdio.h>

int main() {
    unsigned char a = 0b00001111;  // 15
    unsigned char b = ~a;          // NOT
    
    /*
    ~ 0000 1111  (15)
    ─────────────
      1111 0000  (240)
    */
    printf("~%d = %d\n", a, b);   // 240
    
    // signed int-এ NOT
    int x = 0;
    printf("~0 = %d\n", ~x);     // -1 (2's complement)
    
    return 0;
}
```

### Left Shift (<<) ও Right Shift (>>)

```c
#include <stdio.h>

int main() {
    unsigned char a = 0b00000101;  // 5
    
    // Left Shift: প্রতি শিফটে ×2
    printf("5 << 0 = %d\n", a << 0);  // 5
    printf("5 << 1 = %d\n", a << 1);  // 10  (5 × 2)
    printf("5 << 2 = %d\n", a << 2);  // 20  (5 × 4)
    printf("5 << 3 = %d\n", a << 3);  // 40  (5 × 8)
    
    // Right Shift: প্রতি শিফটে ÷2
    unsigned char b = 40;
    printf("\n40 >> 0 = %d\n", b >> 0);  // 40
    printf("40 >> 1 = %d\n", b >> 1);   // 20  (40 ÷ 2)
    printf("40 >> 2 = %d\n", b >> 2);   // 10  (40 ÷ 4)
    printf("40 >> 3 = %d\n", b >> 3);   // 5   (40 ÷ 8)
    
    // 2 এর পাওয়ার
    printf("\n2 এর পাওয়ার:\n");
    for (int i = 0; i < 8; i++) {
        printf("1 << %d = %d\n", i, 1 << i);
    }
    
    return 0;
}
```

---

## ব্যবহারিক বিট ম্যানিপুলেশন

```c
#include <stdio.h>

// n-তম বিট সেট করা (১ করা)
int setBit(int num, int pos) {
    return num | (1 << pos);
}

// n-তম বিট ক্লিয়ার করা (০ করা)
int clearBit(int num, int pos) {
    return num & ~(1 << pos);
}

// n-তম বিট টগল করা
int toggleBit(int num, int pos) {
    return num ^ (1 << pos);
}

// n-তম বিট চেক করা
int checkBit(int num, int pos) {
    return (num >> pos) & 1;
}

// ১ বিটের সংখ্যা গণনা (Brian Kernighan's Algorithm)
int countBits(int num) {
    int count = 0;
    while (num) {
        num &= (num - 1);  // সবচেয়ে ডানের ১ বিট মুছে ফেলে
        count++;
    }
    return count;
}

// 2 এর পাওয়ার কিনা
int isPowerOfTwo(int num) {
    return num > 0 && (num & (num - 1)) == 0;
}

int main() {
    int num = 42;  // 0010 1010
    
    printf("মূল:    %d\n", num);
    printf("বিট ৩ সেট:   %d\n", setBit(num, 3));
    printf("বিট ১ ক্লিয়ার: %d\n", clearBit(num, 1));
    printf("বিট ৪ টগল:   %d\n", toggleBit(num, 4));
    printf("বিট ৫ আছে?   %d\n", checkBit(num, 5));
    
    printf("\n%d তে ১-বিটের সংখ্যা: %d\n", num, countBits(num));
    
    printf("\n2 এর পাওয়ার চেক:\n");
    int tests[] = {1, 2, 3, 4, 8, 16, 15, 32, 64};
    for (int i = 0; i < 9; i++) {
        printf("%3d → %s\n", tests[i], 
               isPowerOfTwo(tests[i]) ? "হ্যাঁ" : "না");
    }
    
    return 0;
}
```

---

## বিট ফ্ল্যাগ (Bit Flags)

```c
#include <stdio.h>

// পারমিশন ফ্ল্যাগ
#define PERM_READ    (1 << 0)  // 001 = 1
#define PERM_WRITE   (1 << 1)  // 010 = 2
#define PERM_EXECUTE (1 << 2)  // 100 = 4

void printPermissions(int flags) {
    printf("পারমিশন: ");
    if (flags & PERM_READ)    printf("পড়া ");
    if (flags & PERM_WRITE)   printf("লেখা ");
    if (flags & PERM_EXECUTE) printf("চালানো ");
    printf("\n");
}

int main() {
    int perms = 0;
    
    // পারমিশন যোগ
    perms |= PERM_READ;
    perms |= PERM_WRITE;
    printPermissions(perms);    // পড়া লেখা
    
    // পারমিশন যোগ
    perms |= PERM_EXECUTE;
    printPermissions(perms);    // পড়া লেখা চালানো
    
    // পারমিশন মুছা
    perms &= ~PERM_WRITE;
    printPermissions(perms);    // পড়া চালানো
    
    // পারমিশন চেক
    if (perms & PERM_READ) {
        printf("পড়ার অনুমতি আছে!\n");
    }
    
    return 0;
}
```

---

## অনুশীলনী

1. একটি সংখ্যার বাইনারি রিপ্রেজেন্টেশন প্রিন্ট করুন
2. দুটি সংখ্যা XOR swap করুন
3. বিট ফ্ল্যাগ ব্যবহার করে একটি রোল-বেসড অ্যাক্সেস কন্ট্রোল তৈরি করুন
4. একটি সংখ্যার বিট উল্টো করুন (reverse bits)

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৭: কম্পাইলেশন ও বাইনারি](../17-কম্পাইলেশন-ও-বাইনারি/)
