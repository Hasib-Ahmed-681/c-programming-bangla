# 📘 অধ্যায় ১২: মেমোরি ম্যানেজমেন্ট (Memory Management)

## মেমোরি লেআউট

একটি C প্রোগ্রাম চলার সময় মেমোরি এভাবে ভাগ হয়:

```
উচ্চ ঠিকানা
┌────────────────────┐
│    স্ট্যাক (Stack)   │ ← লোকাল ভেরিয়েবল, ফাংশন কল
│         ↓          │    (স্বয়ংক্রিয়ভাবে ম্যানেজ)
│                    │
│         ↑          │
│     হিপ (Heap)     │ ← malloc, calloc দিয়ে বরাদ্দ
│                    │    (প্রোগ্রামার ম্যানেজ করবে!)
├────────────────────┤
│   BSS সেগমেন্ট     │ ← ইনিশিয়ালাইজ না করা গ্লোবাল/static
├────────────────────┤
│   Data সেগমেন্ট    │ ← ইনিশিয়ালাইজ করা গ্লোবাল/static
├────────────────────┤
│   Text সেগমেন্ট    │ ← প্রোগ্রামের কোড (read-only)
└────────────────────┘
নিম্ন ঠিকানা
```

---

## স্ট্যাটিক vs ডায়নামিক মেমোরি

| বৈশিষ্ট্য | স্ট্যাটিক (Stack) | ডায়নামিক (Heap) |
|-----------|-------------------|-----------------|
| বরাদ্দ | কম্পাইল টাইমে | রান টাইমে |
| মুক্ত | স্বয়ংক্রিয় | ম্যানুয়াল (`free`) |
| সাইজ | নির্দিষ্ট | পরিবর্তনযোগ্য |
| গতি | দ্রুত | তুলনামূলক ধীর |
| ঝুঁকি | স্ট্যাক ওভারফ্লো | মেমোরি লিক |

---

## malloc() — মেমোরি বরাদ্দ

`malloc` (Memory Allocation) নির্দিষ্ট বাইট মেমোরি বরাদ্দ করে। মেমোরি **ইনিশিয়ালাইজ করা হয় না** (গার্বেজ ভ্যালু থাকে)।

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // সিনট্যাক্স: (টাইপ *)malloc(বাইট_সংখ্যা)
    
    // একটি int-এর জন্য মেমোরি
    int *ptr = (int *)malloc(sizeof(int));
    
    if (ptr == NULL) {
        printf("মেমোরি বরাদ্দ ব্যর্থ!\n");
        return 1;
    }
    
    *ptr = 42;
    printf("মান: %d\n", *ptr);
    
    free(ptr);    // মেমোরি মুক্ত করা আবশ্যিক!
    ptr = NULL;   // ড্যাংলিং পয়েন্টার এড়ানো
    
    // ডায়নামিক অ্যারে
    int n = 5;
    int *arr = (int *)malloc(n * sizeof(int));
    
    if (arr == NULL) {
        printf("মেমোরি বরাদ্দ ব্যর্থ!\n");
        return 1;
    }
    
    // মান রাখা
    for (int i = 0; i < n; i++) {
        arr[i] = (i + 1) * 10;
    }
    
    // প্রিন্ট
    printf("ডায়নামিক অ্যারে: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    
    free(arr);
    arr = NULL;
    
    return 0;
}
```

---

## calloc() — মেমোরি বরাদ্দ ও শূন্য ইনিশিয়ালাইজ

`calloc` (Contiguous Allocation) malloc-এর মতোই, কিন্তু **সব বাইট ০ দিয়ে ইনিশিয়ালাইজ** করে।

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // সিনট্যাক্স: (টাইপ *)calloc(উপাদান_সংখ্যা, প্রতিটির_সাইজ)
    
    int n = 5;
    int *arr = (int *)calloc(n, sizeof(int));
    
    if (arr == NULL) {
        printf("মেমোরি বরাদ্দ ব্যর্থ!\n");
        return 1;
    }
    
    // calloc সব মান 0 দিয়ে ইনিশিয়ালাইজ করে!
    printf("calloc অ্যারে (সব শূন্য): ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);  // 0 0 0 0 0
    }
    printf("\n");
    
    free(arr);
    arr = NULL;
    
    return 0;
}
```

### malloc vs calloc:

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n = 5;
    
    // malloc: গার্বেজ ভ্যালু থাকে
    int *a = (int *)malloc(n * sizeof(int));
    printf("malloc (গার্বেজ): ");
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    printf("\n");
    
    // calloc: সব 0
    int *b = (int *)calloc(n, sizeof(int));
    printf("calloc (শূন্য):   ");
    for (int i = 0; i < n; i++) printf("%d ", b[i]);
    printf("\n");
    
    free(a);
    free(b);
    
    return 0;
}
```

| বৈশিষ্ট্য | malloc | calloc |
|-----------|--------|--------|
| সিনট্যাক্স | `malloc(size)` | `calloc(count, size)` |
| ইনিশিয়ালাইজ | না (গার্বেজ) | হ্যাঁ (সব ০) |
| গতি | সামান্য দ্রুত | সামান্য ধীর |
| ব্যবহার | সাধারণ বরাদ্দ | ০ দিয়ে ইনিশিয়ালাইজ লাগলে |

---

## realloc() — পুনরায় বরাদ্দ (সাইজ পরিবর্তন)

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *arr = (int *)malloc(3 * sizeof(int));
    arr[0] = 10; arr[1] = 20; arr[2] = 30;
    
    printf("আগে (3 উপাদান): ");
    for (int i = 0; i < 3; i++) printf("%d ", arr[i]);
    printf("\n");
    
    // সাইজ বাড়ানো: 3 → 5
    arr = (int *)realloc(arr, 5 * sizeof(int));
    if (arr == NULL) {
        printf("realloc ব্যর্থ!\n");
        return 1;
    }
    
    arr[3] = 40; arr[4] = 50;
    
    printf("পরে (5 উপাদান): ");
    for (int i = 0; i < 5; i++) printf("%d ", arr[i]);
    printf("\n");
    
    // সাইজ কমানো: 5 → 2
    arr = (int *)realloc(arr, 2 * sizeof(int));
    
    printf("কমানোর পরে (2 উপাদান): ");
    for (int i = 0; i < 2; i++) printf("%d ", arr[i]);
    printf("\n");
    
    free(arr);
    arr = NULL;
    
    return 0;
}
```

---

## free() — মেমোরি মুক্ত করা

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr = (int *)malloc(sizeof(int));
    *ptr = 42;
    
    printf("মান: %d\n", *ptr);
    
    free(ptr);      // মেমোরি মুক্ত
    ptr = NULL;     // ✅ সবসময় NULL করুন!
    
    // ⚠️ সাধারণ ভুলসমূহ:
    
    // ১. ডাবল ফ্রি (Double Free) — ক্র্যাশ!
    // free(ptr);   // ❌ ইতিমধ্যে মুক্ত করা হয়েছে!
    
    // ২. মুক্ত করা মেমোরি ব্যবহার (Use After Free)
    // *ptr = 10;   // ❌ ড্যাংলিং পয়েন্টার!
    
    // ৩. স্ট্যাক মেমোরি free করা
    // int x = 5;
    // free(&x);    // ❌ স্ট্যাক মেমোরি free করা যায় না!
    
    return 0;
}
```

---

## 🔴 গার্বেজ ভ্যালু ও মেমোরি লিক

### গার্বেজ ভ্যালু (Garbage Value):

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // ১. লোকাল ভেরিয়েবলে গার্বেজ
    int x;                     // গার্বেজ ভ্যালু!
    printf("গার্বেজ (লোকাল): %d\n", x);
    
    // ২. malloc-এ গার্বেজ
    int *ptr = (int *)malloc(5 * sizeof(int));
    printf("গার্বেজ (malloc): ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", ptr[i]);     // গার্বেজ ভ্যালু!
    }
    printf("\n");
    
    // ✅ ৩. calloc-এ গার্বেজ নেই!
    int *safe = (int *)calloc(5, sizeof(int));
    printf("calloc (শূন্য):   ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", safe[i]);    // সব 0!
    }
    printf("\n");
    
    free(ptr);
    free(safe);
    
    return 0;
}
```

### মেমোরি লিক (Memory Leak):

```c
#include <stdio.h>
#include <stdlib.h>

void memoryLeak() {
    int *ptr = (int *)malloc(100 * sizeof(int));
    // ⚠️ free করা হলো না!
    // ফাংশন শেষে ptr হারিয়ে যাবে, কিন্তু মেমোরি বরাদ্দ থাকবে!
}
// এটি "মেমোরি লিক" — বারবার কল করলে মেমোরি শেষ হয়ে যাবে!

void noLeak() {
    int *ptr = (int *)malloc(100 * sizeof(int));
    // কাজ করো...
    free(ptr);       // ✅ মেমোরি মুক্ত!
    ptr = NULL;
}

int main() {
    // মেমোরি লিক হওয়ার কারণসমূহ:
    
    // ১. free() ভুলে যাওয়া
    int *a = (int *)malloc(sizeof(int));
    // free(a) করা হয়নি!
    
    // ২. পয়েন্টার হারিয়ে ফেলা
    int *b = (int *)malloc(sizeof(int));
    b = (int *)malloc(sizeof(int));  // আগের মেমোরি হারিয়ে গেলো!
    free(b);  // শুধু শেষেরটা free হবে
    
    // ৩. এরর ব্রাঞ্চে free না করা
    int *c = (int *)malloc(sizeof(int));
    if (c == NULL) return 1;
    // যদি ফাংশন মাঝপথে রিটার্ন করে, free হবে না
    free(c);
    
    return 0;
}
```

---

## ডায়নামিক 2D অ্যারে

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int rows = 3, cols = 4;
    
    // ধাপ ১: সারিগুলোর জন্য পয়েন্টার অ্যারে বরাদ্দ
    int **matrix = (int **)malloc(rows * sizeof(int *));
    
    // ধাপ ২: প্রতিটি সারির জন্য কলাম বরাদ্দ
    for (int i = 0; i < rows; i++) {
        matrix[i] = (int *)calloc(cols, sizeof(int));
    }
    
    // মান রাখা
    int count = 1;
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            matrix[i][j] = count++;
        }
    }
    
    // প্রিন্ট
    printf("ডায়নামিক 2D অ্যারে:\n");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            printf("%4d", matrix[i][j]);
        }
        printf("\n");
    }
    
    // ✅ মুক্ত করা (উল্টো ক্রমে!)
    for (int i = 0; i < rows; i++) {
        free(matrix[i]);   // প্রথমে প্রতিটি সারি
    }
    free(matrix);          // তারপর পয়েন্টার অ্যারে
    matrix = NULL;
    
    return 0;
}
```

---

## সেরা অভ্যাস (Best Practices)

```c
// ১. সবসময় NULL চেক করুন
int *ptr = (int *)malloc(sizeof(int));
if (ptr == NULL) {
    fprintf(stderr, "মেমোরি বরাদ্দ ব্যর্থ!\n");
    exit(EXIT_FAILURE);
}

// ২. free() এর পরে NULL করুন
free(ptr);
ptr = NULL;

// ৩. sizeof ব্যবহার করুন, হার্ডকোড নয়
int *arr = (int *)malloc(10 * sizeof(int));      // ✅
// int *arr = (int *)malloc(40);                  // ❌ হার্ডকোড

// ৪. বরাদ্দ ও মুক্ত জোড়ায় জোড়ায় থাকতে হবে
// প্রতিটি malloc/calloc-এর জন্য একটি free থাকতে হবে
```

---

## অনুশীলনী

1. ডায়নামিক অ্যারে তৈরি করুন এবং ব্যবহারকারীর কাছ থেকে সাইজ ইনপুট নিন
2. realloc ব্যবহার করে অ্যারের সাইজ বাড়ানোর প্রোগ্রাম লিখুন
3. ডায়নামিক 2D ম্যাট্রিক্স তৈরি করে যোগ করুন
4. একটি ফাংশন লিখুন যা ডায়নামিক্যালি স্ট্রিং কপি করে (strdup)

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৩: স্ট্রাকচার ও ইউনিয়ন](../13-স্ট্রাকচার-ও-ইউনিয়ন/)
