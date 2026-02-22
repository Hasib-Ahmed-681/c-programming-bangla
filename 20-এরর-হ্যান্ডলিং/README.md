# 📘 অধ্যায় ২০: এরর হ্যান্ডলিং ও ডিবাগিং (Error Handling & Debugging)

## C-তে এরর হ্যান্ডলিং কেন গুরুত্বপূর্ণ?

C-তে try/catch নেই। প্রোগ্রামারকে নিজে এরর চেক করতে হয়।

```
এরর → প্রোগ্রাম ক্র্যাশ / ভুল ফলাফল / নিরাপত্তা সমস্যা
```

---

## রিটার্ন ভ্যালু দিয়ে এরর হ্যান্ডলিং

```c
#include <stdio.h>

// ফাংশন সফল হলে 0, ব্যর্থ হলে -1 রিটার্ন করে
int divide(int a, int b, float *result) {
    if (b == 0) {
        return -1;  // এরর: শূন্য দিয়ে ভাগ
    }
    *result = (float)a / b;
    return 0;  // সফল
}

int main() {
    float result;
    
    if (divide(10, 3, &result) == 0) {
        printf("10 / 3 = %.2f\n", result);
    } else {
        printf("এরর: শূন্য দিয়ে ভাগ করা যায় না!\n");
    }
    
    if (divide(10, 0, &result) == 0) {
        printf("10 / 0 = %.2f\n", result);
    } else {
        printf("এরর: শূন্য দিয়ে ভাগ করা যায় না!\n");
    }
    
    return 0;
}
```

---

## errno — সিস্টেম এরর নম্বর

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>

int main() {
    // errno প্রথমে 0 (কোনো এরর নেই)
    printf("errno = %d\n", errno);
    
    FILE *fp = fopen("নেই_এমন_ফাইল.txt", "r");
    
    if (fp == NULL) {
        // errno সেট হয়েছে
        printf("errno = %d\n", errno);          // 2 (ENOENT)
        printf("এরর: %s\n", strerror(errno));   // "No such file or directory"
    }
    
    return 0;
}
```

### সাধারণ errno মান

| errno | ম্যাক্রো    | অর্থ                    |
|-------|-------------|--------------------------|
| 1     | EPERM       | অনুমতি নেই              |
| 2     | ENOENT      | ফাইল/ডিরেক্টরি নেই     |
| 12    | ENOMEM      | মেমোরি শেষ              |
| 13    | EACCES      | অ্যাক্সেস নিষিদ্ধ      |
| 22    | EINVAL      | অবৈধ আর্গুমেন্ট        |

---

## perror() — এরর মেসেজ প্রিন্ট

```c
#include <stdio.h>
#include <math.h>
#include <errno.h>

int main() {
    // ফাইল এরর
    FILE *fp = fopen("/root/secret.txt", "r");
    if (fp == NULL) {
        perror("ফাইল খোলা ব্যর্থ");
        // আউটপুট: "ফাইল খোলা ব্যর্থ: No such file or directory"
    }
    
    // গণিত এরর
    errno = 0;
    double result = sqrt(-1);
    if (errno != 0) {
        perror("sqrt এরর");
        // আউটপুট: "sqrt এরর: Numerical argument out of domain"
    }
    
    return 0;
}
```

---

## সেগমেন্টেশন ফল্ট (Segfault — SIGSEGV)

সেগফল্ট হলো সবচেয়ে ভয়ঙ্কর এরর — প্রোগ্রাম সাথে সাথে মারা যায়!

### সেগফল্টের কারণসমূহ

```c
// ১. NULL পয়েন্টার ডিরেফারেন্স
int *p = NULL;
*p = 10;           // 💀 সেগফল্ট!

// ২. ফ্রি করা মেমোরি অ্যাক্সেস (Dangling Pointer)
int *p = malloc(sizeof(int));
free(p);
*p = 10;           // 💀 সেগফল্ট! (অনির্ধারিত আচরণ)

// ৩. অ্যারের বাইরে অ্যাক্সেস
int arr[5];
arr[100] = 10;     // 💀 সেগফল্ট হতে পারে

// ৪. স্ট্যাক ওভারফ্লো (অসীম রিকার্সন)
void infinite() {
    infinite();     // 💀 Stack Overflow!
}

// ৫. Read-only মেমোরিতে লেখা
char *str = "hello";
str[0] = 'H';      // 💀 সেগফল্ট!
```

### সেগফল্ট প্রতিরোধ

```c
#include <stdio.h>
#include <stdlib.h>

// নিরাপদ malloc
void* safe_malloc(size_t size) {
    void *ptr = malloc(size);
    if (ptr == NULL) {
        fprintf(stderr, "মেমোরি বরাদ্দ ব্যর্থ! (%zu bytes)\n", size);
        exit(EXIT_FAILURE);
    }
    return ptr;
}

// নিরাপদ ফ্রি
void safe_free(void **ptr) {
    if (ptr != NULL && *ptr != NULL) {
        free(*ptr);
        *ptr = NULL;  // ড্যাংলিং পয়েন্টার প্রতিরোধ
    }
}

int main() {
    int *arr = (int *)safe_malloc(5 * sizeof(int));
    
    // ব্যবহার
    for (int i = 0; i < 5; i++) {
        arr[i] = i * 10;
    }
    
    // নিরাপদে মুছে ফেলা
    safe_free((void **)&arr);
    
    // arr এখন NULL, আর সেগফল্ট হবে না
    if (arr != NULL) {
        printf("%d\n", arr[0]);
    } else {
        printf("পয়েন্টার NULL, নিরাপদ!\n");
    }
    
    return 0;
}
```

---

## assert() — ডিবাগিং সহায়ক

```c
#include <stdio.h>
#include <assert.h>

int factorial(int n) {
    assert(n >= 0);  // n ঋণাত্মক হলে প্রোগ্রাম থামবে
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

int main() {
    printf("5! = %d\n", factorial(5));   // 120
    printf("-1! = %d\n", factorial(-1)); // Assertion failed!
    return 0;
}
```

```
// আউটপুট:
// 5! = 120
// Assertion failed: n >= 0, file main.c, line 5
```

> ⚠️ `NDEBUG` ডিফাইন করলে assert বন্ধ হয়:
> ```
> gcc -DNDEBUG program.c    // assert নিষ্ক্রিয়
> ```

---

## সিগন্যাল হ্যান্ডলিং (Signal Handling)

```c
#include <stdio.h>
#include <signal.h>
#include <stdlib.h>

// সেগফল্ট হ্যান্ডলার
void segfault_handler(int sig) {
    fprintf(stderr, "সেগমেন্টেশন ফল্ট ধরা হয়েছে! (সিগন্যাল %d)\n", sig);
    exit(EXIT_FAILURE);
}

// Ctrl+C হ্যান্ডলার
void interrupt_handler(int sig) {
    printf("\nCtrl+C চাপা হয়েছে! প্রোগ্রাম বন্ধ হচ্ছে...\n");
    exit(0);
}

int main() {
    signal(SIGSEGV, segfault_handler);
    signal(SIGINT, interrupt_handler);
    
    printf("প্রোগ্রাম চলছে... (Ctrl+C দিয়ে থামান)\n");
    
    // সেগফল্ট পরীক্ষা
    int *p = NULL;
    // *p = 10;  // এটি uncomment করলে হ্যান্ডলার কাজ করবে
    
    while (1) {
        // অপেক্ষা
    }
    
    return 0;
}
```

### সাধারণ সিগন্যাল

| সিগন্যাল | নম্বর | অর্থ                       |
|-----------|--------|----------------------------|
| SIGINT    | 2      | Ctrl+C (ইন্টারাপ্ট)        |
| SIGFPE    | 8      | গাণিতিক এরর (0 দিয়ে ভাগ)  |
| SIGSEGV   | 11     | সেগমেন্টেশন ফল্ট           |
| SIGTERM   | 15     | টার্মিনেশন রিকোয়েস্ট      |
| SIGABRT   | 6      | abort() কল                 |

---

## setjmp/longjmp — নন-লোকাল জাম্প

C-তে try/catch এর বিকল্প (তবে সতর্কতার সাথে ব্যবহার করুন):

```c
#include <stdio.h>
#include <setjmp.h>

jmp_buf jump_buffer;

void riskyFunction() {
    printf("ঝুঁকিপূর্ণ ফাংশনে আছি...\n");
    longjmp(jump_buffer, 1);   // "throw" এর মতো
    printf("এই লাইন কখনো চলবে না\n");
}

int main() {
    int error_code = setjmp(jump_buffer);  // "try" এর মতো
    
    if (error_code == 0) {
        // প্রথমবার — স্বাভাবিক কোড
        printf("কোড শুরু হচ্ছে...\n");
        riskyFunction();
    } else {
        // longjmp থেকে ফিরে এসেছি — "catch" ব্লক
        printf("এরর ধরা হয়েছে! কোড: %d\n", error_code);
    }
    
    printf("প্রোগ্রাম চলছে...\n");
    return 0;
}
```

```
// আউটপুট:
// কোড শুরু হচ্ছে...
// ঝুঁকিপূর্ণ ফাংশনে আছি...
// এরর ধরা হয়েছে! কোড: 1
// প্রোগ্রাম চলছে...
```

---

## ডিফেনসিভ প্রোগ্রামিং — সেরা অভ্যাস

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>

// ১. সবসময় রিটার্ন ভ্যালু চেক করুন
void example_file() {
    FILE *fp = fopen("data.txt", "r");
    if (fp == NULL) {
        perror("fopen");
        return;
    }
    // ব্যবহার...
    fclose(fp);
}

// ২. malloc/calloc সবসময় চেক করুন
void example_malloc() {
    int *arr = malloc(100 * sizeof(int));
    if (arr == NULL) {
        fprintf(stderr, "malloc ব্যর্থ\n");
        return;
    }
    // ব্যবহার...
    free(arr);
    arr = NULL;  // ড্যাংলিং পয়েন্টার এড়ান
}

// ৩. বাউন্ড চেক করুন
void example_bounds() {
    int arr[10];
    int index = 15;
    
    if (index >= 0 && index < 10) {
        arr[index] = 100;
    } else {
        printf("সীমার বাইরে! index=%d\n", index);
    }
}

// ৪. ইনপুট ভ্যালিডেশন
int getPositiveInt() {
    int n;
    do {
        printf("একটি ধনাত্মক সংখ্যা দিন: ");
        if (scanf("%d", &n) != 1) {
            // scanf ব্যর্থ — ইনপুট বাফার পরিষ্কার
            while (getchar() != '\n');
            n = -1;
        }
    } while (n <= 0);
    return n;
}

// ৫. এরর কোড প্যাটার্ন
typedef enum {
    ERR_OK = 0,
    ERR_NULL_PTR,
    ERR_OUT_OF_MEMORY,
    ERR_INVALID_PARAM,
    ERR_FILE_NOT_FOUND,
    ERR_OVERFLOW
} ErrorCode;

const char* errorMessage(ErrorCode err) {
    switch (err) {
        case ERR_OK:             return "সফল";
        case ERR_NULL_PTR:       return "NULL পয়েন্টার";
        case ERR_OUT_OF_MEMORY:  return "মেমোরি শেষ";
        case ERR_INVALID_PARAM:  return "অবৈধ প্যারামিটার";
        case ERR_FILE_NOT_FOUND: return "ফাইল পাওয়া যায়নি";
        case ERR_OVERFLOW:       return "ওভারফ্লো";
        default:                 return "অজানা এরর";
    }
}

int main() {
    ErrorCode err = ERR_FILE_NOT_FOUND;
    printf("এরর: %s\n", errorMessage(err));
    
    return 0;
}
```

---

## GDB দিয়ে সেগফল্ট ডিবাগ

```bash
# ১. ডিবাগ তথ্য সহ কম্পাইল
gcc -g -o program program.c

# ২. GDB চালু
gdb ./program

# ৩. প্রোগ্রাম রান
(gdb) run

# সেগফল্ট হলে:
# Program received signal SIGSEGV, Segmentation fault.

# ৪. কোথায় ক্র্যাশ হয়েছে দেখুন
(gdb) backtrace    # কল স্ট্যাক দেখুন
(gdb) frame 0      # ক্র্যাশের ফ্রেমে যান
(gdb) print p      # ভেরিয়েবলের মান দেখুন
(gdb) list         # আশেপাশের কোড দেখুন
```

---

## Valgrind দিয়ে মেমোরি লিক খোঁজা (Linux)

```bash
# ১. কম্পাইল
gcc -g -o program program.c

# ২. Valgrind চালু
valgrind --leak-check=full ./program

# আউটপুট উদাহরণ:
# ==1234== LEAK SUMMARY:
# ==1234==    definitely lost: 40 bytes in 1 blocks
# ==1234==    indirectly lost: 0 bytes in 0 blocks
```

---

## অনুশীলনী

1. একটি ফাংশন লিখুন যেটি ফাইল পড়ে এবং সব ধরনের এরর হ্যান্ডেল করে (ফাইল নেই, পড়তে পারছে না, ইত্যাদি)
2. আপনার নিজের `safe_strcat()` লিখুন যেটি বাফার ওভারফ্লো চেক করে
3. একটি প্রোগ্রাম লিখুন যেখানে সিগন্যাল হ্যান্ডলার ব্যবহার করে `SIGINT` ধরা হবে

---

## 🎉 অভিনন্দন!

আপনি C প্রোগ্রামিং-এর সকল মূল বিষয় শিখেছেন! এই ডকুমেন্টেশনে আমরা কভার করেছি:

- ✅ ভূমিকা ও পরিবেশ সেটআপ
- ✅ ডেটা টাইপ, ভেরিয়েবল, অপারেটর
- ✅ কন্ট্রোল ফ্লো ও ফাংশন
- ✅ অ্যারে ও স্ট্রিং
- ✅ পয়েন্টার ও মেমোরি ম্যানেজমেন্ট
- ✅ স্ট্রাকচার, ইউনিয়ন, ফাইল I/O
- ✅ প্রিপ্রসেসর ও বিটওয়াইজ অপারেশন
- ✅ কম্পাইলেশন, অ্যাডভান্সড পয়েন্টার
- ✅ ডায়নামিক ডেটা স্ট্রাকচার
- ✅ এরর হ্যান্ডলিং ও ডিবাগিং

➡️ [মূল পৃষ্ঠায় ফিরে যান](../README.md)
