# 📘 অধ্যায় ০৪: ডেটা টাইপ (Data Types)

## ডেটা টাইপ কী?

ডেটা টাইপ হলো ভেরিয়েবল কোন ধরনের ডেটা সংরক্ষণ করবে তা নির্ধারণ করে। C ভাষায় প্রতিটি ভেরিয়েবলের একটি ডেটা টাইপ থাকে যা বলে দেয়:
- কত বাইট মেমোরি ব্যবহার হবে
- কোন রেঞ্জের মান রাখা যাবে
- কোন ধরনের অপারেশন করা যাবে

---

## ডেটা টাইপের শ্রেণীবিভাগ

```
ডেটা টাইপ
├── প্রাইমারি / বেসিক (Primary)
│   ├── int      (পূর্ণসংখ্যা)
│   ├── float    (দশমিক সংখ্যা - একক নির্ভুলতা)
│   ├── double   (দশমিক সংখ্যা - দ্বৈত নির্ভুলতা)
│   ├── char     (অক্ষর)
│   └── void     (শূন্য/কোন মান নেই)
│
├── ডেরাইভড (Derived)
│   ├── অ্যারে (Array)
│   ├── পয়েন্টার (Pointer)
│   ├── স্ট্রাকচার (Structure)
│   ├── ইউনিয়ন (Union)
│   └── ফাংশন (Function)
│
└── এনামারেশন (Enumeration)
    └── enum
```

---

## প্রাইমারি ডেটা টাইপ বিস্তারিত

### ১. int (পূর্ণসংখ্যা)

```c
#include <stdio.h>

int main() {
    int age = 25;              // সাধারণ পূর্ণসংখ্যা
    int temperature = -10;     // ঋণাত্মক সংখ্যাও রাখা যায়
    int population = 1000000;  // বড় সংখ্যা
    
    printf("বয়স: %d\n", age);
    printf("তাপমাত্রা: %d\n", temperature);
    printf("জনসংখ্যা: %d\n", population);
    
    // int এর সাইজ
    printf("int এর সাইজ: %zu বাইট\n", sizeof(int));  // সাধারণত ৪ বাইট
    
    return 0;
}
```

### ২. float (একক নির্ভুলতা দশমিক)

```c
#include <stdio.h>

int main() {
    float pi = 3.14159f;        // f সাফিক্স (ঐচ্ছিক)
    float height = 5.8f;
    float price = 99.99f;
    
    printf("পাই: %f\n", pi);           // ৬ দশমিক (ডিফল্ট)
    printf("পাই: %.2f\n", pi);         // ২ দশমিক
    printf("উচ্চতা: %.1f ফুট\n", height);
    printf("দাম: %.2f টাকা\n", price);
    
    printf("float এর সাইজ: %zu বাইট\n", sizeof(float));  // ৪ বাইট
    
    return 0;
}
```

### ৩. double (দ্বৈত নির্ভুলতা দশমিক)

```c
#include <stdio.h>

int main() {
    double pi = 3.14159265358979;   // বেশি নির্ভুল
    double bigNum = 1.7976931e+308; // খুব বড় সংখ্যা
    
    printf("পাই (float):  %.10f\n", (float)pi);   // কম নির্ভুল
    printf("পাই (double): %.10lf\n", pi);          // বেশি নির্ভুল
    
    printf("double এর সাইজ: %zu বাইট\n", sizeof(double));  // ৮ বাইট
    
    return 0;
}
```

**float vs double:**
| বৈশিষ্ট্য | float | double |
|-----------|-------|--------|
| সাইজ | ৪ বাইট | ৮ বাইট |
| নির্ভুলতা | ৬-৭ ডিজিট | ১৫-১৬ ডিজিট |
| ফরম্যাট | `%f` | `%lf` |
| ব্যবহার | কম মেমোরি লাগলে | বেশি নির্ভুলতা লাগলে |

### ৪. char (অক্ষর)

```c
#include <stdio.h>

int main() {
    char grade = 'A';          // একটি অক্ষর (সিঙ্গেল কোটে)
    char digit = '5';          // সংখ্যার অক্ষর ('5' ≠ 5)
    char newline = '\n';       // এস্কেপ সিকোয়েন্স
    
    printf("গ্রেড: %c\n", grade);
    printf("ASCII মান: %d\n", grade);      // A = 65
    printf("char এর সাইজ: %zu বাইট\n", sizeof(char));  // ১ বাইট
    
    // ASCII টেবিলের কিছু মান
    printf("\nASCII উদাহরণ:\n");
    printf("'A' = %d\n", 'A');  // 65
    printf("'Z' = %d\n", 'Z');  // 90
    printf("'a' = %d\n", 'a');  // 97
    printf("'z' = %d\n", 'z');  // 122
    printf("'0' = %d\n", '0');  // 48
    printf("'9' = %d\n", '9');  // 57
    
    return 0;
}
```

### ৫. void (শূন্য)

`void` এর অর্থ "কোন মান নেই"। তিনটি জায়গায় ব্যবহার হয়:

```c
#include <stdio.h>

// ১. ফাংশন কিছু রিটার্ন করে না
void sayHello() {
    printf("হ্যালো!\n");
}

// ২. ফাংশন কোন প্যারামিটার নেয় না
int getAge(void) {
    return 25;
}

// ৩. void পয়েন্টার (যেকোনো টাইপ পয়েন্ট করতে পারে)
// void *ptr; — পরবর্তী অধ্যায়ে বিস্তারিত

int main() {
    sayHello();
    printf("বয়স: %d\n", getAge());
    return 0;
}
```

---

## 🔴 signed ও unsigned (অত্যন্ত গুরুত্বপূর্ণ!)

### signed (সাইনড) — ডিফল্ট

`signed` ভেরিয়েবল ধনাত্মক (+) এবং ঋণাত্মক (-) দুই ধরনের মান রাখতে পারে।

```c
#include <stdio.h>

int main() {
    signed int a = 100;    // ধনাত্মক
    signed int b = -100;   // ঋণাত্মক
    int c = -50;           // int মানেই signed int
    
    printf("a = %d\n", a);   // 100
    printf("b = %d\n", b);   // -100
    printf("c = %d\n", c);   // -50
    
    return 0;
}
```

### unsigned (আনসাইনড) — শুধু ধনাত্মক

`unsigned` ভেরিয়েবল শুধু ধনাত্মক মান (এবং ০) রাখতে পারে। ফলে বেশি বড় ধনাত্মক সংখ্যা রাখা যায়।

```c
#include <stdio.h>

int main() {
    unsigned int age = 25;           // শুধু ধনাত্মক
    unsigned int count = 0;          // শূন্যও রাখা যায়
    // unsigned int wrong = -5;      // ভুল! আচরণ অনির্ধারিত!
    
    printf("বয়স: %u\n", age);       // %u → unsigned
    printf("কাউন্ট: %u\n", count);
    
    return 0;
}
```

### signed vs unsigned তুলনা (int এর ক্ষেত্রে):

```
signed int (৪ বাইট = ৩২ বিট):
┌─────────────────────────────────────────┐
│ ১ বিট (চিহ্ন) │    ৩১ বিট (মান)        │
│  + বা -        │                        │
└─────────────────────────────────────────┘
রেঞ্জ: -2,147,483,648 থেকে 2,147,483,647

unsigned int (৪ বাইট = ৩২ বিট):
┌─────────────────────────────────────────┐
│            ৩২ বিট (সব মান)              │
│       (কোন চিহ্ন বিট নেই)              │
└─────────────────────────────────────────┘
রেঞ্জ: 0 থেকে 4,294,967,295
```

### ⚠️ unsigned এ ঋণাত্মক মান দিলে কী হয়?

```c
#include <stdio.h>

int main() {
    unsigned int x = -1;  // বিপজ্জনক!
    
    printf("x = %u\n", x);  // আউটপুট: 4294967295!
    // কারণ: -1 এর বাইনারি (2's complement) হলো সব 1
    // unsigned হিসেবে পড়লে এটি সর্বোচ্চ মান
    
    // আরেকটি উদাহরণ
    unsigned int y = 0;
    y = y - 1;  // 0 থেকে 1 বিয়োগ
    printf("y = %u\n", y);  // আউটপুট: 4294967295! (wrap around/overflow)
    
    return 0;
}
```

> ⚠️ **সতর্কতা:** unsigned ভেরিয়েবলে ঋণাত্মক মান অ্যাসাইন করলে **wrap around** হয়! এটি একটি সাধারণ বাগের কারণ।

---

## টাইপ মডিফায়ার (Type Modifiers)

### short ও long

```c
#include <stdio.h>
#include <limits.h>  // INT_MAX, INT_MIN ইত্যাদি

int main() {
    short int s = 100;
    long int l = 1000000L;
    long long int ll = 9223372036854775807LL;
    
    printf("short int:     %hd  (সাইজ: %zu বাইট)\n", s, sizeof(short));
    printf("int:           %d   (সাইজ: %zu বাইট)\n", 100, sizeof(int));
    printf("long int:      %ld  (সাইজ: %zu বাইট)\n", l, sizeof(long));
    printf("long long int: %lld (সাইজ: %zu বাইট)\n", ll, sizeof(long long));
    
    return 0;
}
```

### সম্পূর্ণ ডেটা টাইপ টেবিল:

| ডেটা টাইপ | সাইজ (বাইট) | রেঞ্জ | ফরম্যাট |
|-----------|------------|-------|---------|
| `char` | ১ | -128 থেকে 127 | `%c` |
| `unsigned char` | ১ | 0 থেকে 255 | `%c` |
| `short` | ২ | -32,768 থেকে 32,767 | `%hd` |
| `unsigned short` | ২ | 0 থেকে 65,535 | `%hu` |
| `int` | ৪ | -2,147,483,648 থেকে 2,147,483,647 | `%d` |
| `unsigned int` | ৪ | 0 থেকে 4,294,967,295 | `%u` |
| `long` | ৪/৮ | -2^31 থেকে 2^31-1 | `%ld` |
| `unsigned long` | ৪/৮ | 0 থেকে 2^32-1 | `%lu` |
| `long long` | ৮ | -2^63 থেকে 2^63-1 | `%lld` |
| `unsigned long long` | ৮ | 0 থেকে 2^64-1 | `%llu` |
| `float` | ৪ | ±3.4×10^38 | `%f` |
| `double` | ৮ | ±1.7×10^308 | `%lf` |
| `long double` | ১২/১৬ | ±1.1×10^4932 | `%Lf` |

---

## sizeof অপারেটর

`sizeof` কোন ডেটা টাইপ বা ভেরিয়েবল কত বাইট মেমোরি নেয় তা বলে:

```c
#include <stdio.h>

int main() {
    printf("=== ডেটা টাইপের সাইজ ===\n\n");
    
    printf("char:           %zu বাইট\n", sizeof(char));
    printf("short:          %zu বাইট\n", sizeof(short));
    printf("int:            %zu বাইট\n", sizeof(int));
    printf("long:           %zu বাইট\n", sizeof(long));
    printf("long long:      %zu বাইট\n", sizeof(long long));
    printf("float:          %zu বাইট\n", sizeof(float));
    printf("double:         %zu বাইট\n", sizeof(double));
    printf("long double:    %zu বাইট\n", sizeof(long double));
    
    printf("\n=== unsigned ===\n\n");
    printf("unsigned char:  %zu বাইট\n", sizeof(unsigned char));
    printf("unsigned int:   %zu বাইট\n", sizeof(unsigned int));
    printf("unsigned long:  %zu বাইট\n", sizeof(unsigned long));
    
    // ভেরিয়েবলের সাইজও দেখা যায়
    int arr[10];
    printf("\nint arr[10] এর সাইজ: %zu বাইট\n", sizeof(arr));        // 40
    printf("অ্যারের উপাদান সংখ্যা: %zu\n", sizeof(arr)/sizeof(arr[0])); // 10
    
    return 0;
}
```

---

## limits.h — সীমা জানা

```c
#include <stdio.h>
#include <limits.h>   // পূর্ণসংখ্যার সীমা
#include <float.h>    // দশমিক সংখ্যার সীমা

int main() {
    printf("=== পূর্ণসংখ্যার সীমা ===\n");
    printf("CHAR_MIN:   %d\n", CHAR_MIN);       // -128
    printf("CHAR_MAX:   %d\n", CHAR_MAX);       //  127
    printf("UCHAR_MAX:  %u\n", UCHAR_MAX);      //  255
    printf("INT_MIN:    %d\n", INT_MIN);         // -2147483648
    printf("INT_MAX:    %d\n", INT_MAX);         //  2147483647
    printf("UINT_MAX:   %u\n", UINT_MAX);        //  4294967295
    printf("LONG_MIN:   %ld\n", LONG_MIN);
    printf("LONG_MAX:   %ld\n", LONG_MAX);
    printf("LLONG_MAX:  %lld\n", LLONG_MAX);
    
    printf("\n=== দশমিক সংখ্যার সীমা ===\n");
    printf("FLT_MIN:    %e\n", FLT_MIN);
    printf("FLT_MAX:    %e\n", FLT_MAX);
    printf("DBL_MIN:    %e\n", DBL_MIN);
    printf("DBL_MAX:    %e\n", DBL_MAX);
    
    return 0;
}
```

---

## টাইপ কাস্টিং (Type Casting)

### ইমপ্লিসিট কাস্টিং (Implicit — স্বয়ংক্রিয়)

```c
#include <stdio.h>

int main() {
    int a = 10;
    float b = a;      // int → float (স্বয়ংক্রিয়)
    double c = b;     // float → double (স্বয়ংক্রিয়)
    
    printf("a (int)    = %d\n", a);
    printf("b (float)  = %f\n", b);
    printf("c (double) = %lf\n", c);
    
    // ছোট টাইপ স্বয়ংক্রিয়ভাবে বড় টাইপে রূপান্তর হয়
    // char → short → int → long → float → double
    
    int x = 5, y = 2;
    float result = x / y;      // ⚠️ 2.000000! (int ÷ int = int)
    printf("5/2 = %f\n", result);   // আউটপুট: 2.000000
    
    return 0;
}
```

### এক্সপ্লিসিট কাস্টিং (Explicit — ম্যানুয়াল)

```c
#include <stdio.h>

int main() {
    int x = 5, y = 2;
    
    // সঠিক ভাগফল পেতে কাস্ট করতে হবে
    float result = (float)x / y;    // 2.500000
    printf("5/2 = %f\n", result);
    
    // double থেকে int (ডেটা হারানোর সম্ভাবনা!)
    double pi = 3.14159;
    int intPi = (int)pi;            // 3 (দশমিক অংশ বাদ যাবে)
    printf("pi = %f, intPi = %d\n", pi, intPi);
    
    // char ↔ int
    char ch = 'A';
    int ascii = (int)ch;            // 65
    printf("'%c' এর ASCII মান: %d\n", ch, ascii);
    
    char newCh = (char)97;          // 'a'
    printf("ASCII 97 = '%c'\n", newCh);
    
    return 0;
}
```

> ⚠️ **সতর্কতা:** বড় টাইপ থেকে ছোট টাইপে কাস্ট করলে ডেটা হারানোর সম্ভাবনা থাকে!

---

## বাইনারি রিপ্রেজেন্টেশন ও সাইনড সংখ্যা

কম্পিউটার সব সংখ্যা বাইনারিতে (0 এবং 1) সংরক্ষণ করে।

### ধনাত্মক সংখ্যার বাইনারি:
```
দশমিক ৫  = বাইনারি 00000101
দশমিক ১০ = বাইনারি 00001010
দশমিক ১   = বাইনারি 00000001
```

### ঋণাত্মক সংখ্যা — 2's Complement:
ঋণাত্মক সংখ্যা সংরক্ষণে **2's complement** পদ্ধতি ব্যবহার হয়:

```
ধাপ ১: ধনাত্মক সংখ্যার বাইনারি লিখুন
ধাপ ২: সব বিট উল্টে দিন (0→1, 1→0) — এটি 1's complement
ধাপ ৩: ১ যোগ করুন — এটি 2's complement

উদাহরণ: -5 (8-বিট)
ধাপ ১: +5 = 00000101
ধাপ ২: 1's complement = 11111010
ধাপ ৩: +1 = 11111011 ← এটি -5
```

```c
#include <stdio.h>

// কোন সংখ্যার বাইনারি দেখানোর ফাংশন
void printBinary(int num, int bits) {
    for (int i = bits - 1; i >= 0; i--) {
        printf("%d", (num >> i) & 1);
        if (i % 4 == 0) printf(" ");  // ৪ বিট পর পর স্পেস
    }
    printf("\n");
}

int main() {
    printf("5  এর বাইনারি (8-বিট):  ");
    printBinary(5, 8);
    
    printf("-5 এর বাইনারি (8-বিট):  ");
    printBinary(-5, 8);
    
    printf("255 এর বাইনারি (8-বিট): ");
    printBinary(255, 8);
    
    return 0;
}
```

---

## অনুশীলনী

1. সব ডেটা টাইপের সাইজ `sizeof` দিয়ে প্রিন্ট করুন
2. signed ও unsigned int-এর সর্বোচ্চ ও সর্বনিম্ন মান প্রিন্ট করুন
3. একটি float ও double ভেরিয়েবলে ১৫ ডিজিটের সংখ্যা রেখে পার্থক্য দেখুন
4. এক্সপ্লিসিট কাস্টিং করে সেলসিয়াস thেকে ফারেনহাইট কনভার্ট করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ০৫: ভেরিয়েবল ও কনস্ট্যান্ট](../05-ভেরিয়েবল-ও-কনস্ট্যান্ট/)
