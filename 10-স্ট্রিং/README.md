# 📘 অধ্যায় ১০: স্ট্রিং (Strings)

## C-তে স্ট্রিং কী?

C-তে আলাদা স্ট্রিং ডেটা টাইপ নেই। স্ট্রিং হলো **char অ্যারে** যার শেষে **নাল ক্যারেক্টার (`\0`)** থাকে।

```
স্ট্রিং: "Hello"

ইনডেক্স:  [0]  [1]  [2]  [3]  [4]  [5]
মান:       'H'  'e'  'l'  'l'  'o'  '\0'
                                      ↑
                                  নাল টার্মিনেটর
```

> 🔑 `\0` (নাল ক্যারেক্টার) স্ট্রিংয়ের শেষ নির্দেশ করে। এটি ছাড়া C বুঝতে পারবে না স্ট্রিং কোথায় শেষ।

---

## স্ট্রিং ডিক্লারেশন ও ইনিশিয়ালাইজেশন

```c
#include <stdio.h>

int main() {
    // পদ্ধতি ১: char অ্যারে দিয়ে
    char name1[20] = "রাহুল";              // \0 স্বয়ংক্রিয়ভাবে যোগ হয়
    
    // পদ্ধতি ২: অক্ষর অক্ষর দিয়ে
    char name2[] = {'H', 'e', 'l', 'l', 'o', '\0'};  // \0 দিতে হবে!
    
    // পদ্ধতি ৩: সাইজ ছাড়া
    char greeting[] = "স্বাগতম";           // সাইজ স্বয়ংক্রিয়
    
    // পদ্ধতি ৪: পয়েন্টার দিয়ে (শুধু পড়ার জন্য!)
    const char *msg = "Hello World";       // স্ট্রিং লিটারেল
    
    printf("%s\n", name1);
    printf("%s\n", name2);
    printf("%s\n", greeting);
    printf("%s\n", msg);
    
    // ⚠️ \0 ভুলে গেলে কী হয়?
    char bad[] = {'H', 'i'};  // \0 নেই!
    printf("bad: %s\n", bad); // গার্বেজ প্রিন্ট হতে পারে!
    
    return 0;
}
```

---

## স্ট্রিং ইনপুট/আউটপুট

```c
#include <stdio.h>

int main() {
    char name[50];
    char fullName[100];
    
    // scanf: স্পেস পর্যন্ত পড়ে (স্পেসের পরে পড়ে না!)
    printf("নাম (স্পেস ছাড়া): ");
    scanf("%s", name);             // & লাগে না! (অ্যারে = পয়েন্টার)
    printf("নাম: %s\n", name);
    
    // fgets: পুরো লাইন পড়ে (স্পেস সহ) — সবচেয়ে নিরাপদ!
    getchar();  // scanf এর পরে বাফারে থাকা \n পরিষ্কার করা
    printf("পুরো নাম: ");
    fgets(fullName, sizeof(fullName), stdin);
    printf("পুরো নাম: %s", fullName);  // fgets \n ও রাখে
    
    // puts: স্ট্রিং প্রিন্ট + নতুন লাইন
    puts("puts() দিয়ে প্রিন্ট");
    
    // printf দিয়ে ফরম্যাটেড প্রিন্ট
    printf("ফরম্যাটেড: [%-20s]\n", name);  // বামে সাজানো, ২০ ক্যারেক্টার
    printf("ফরম্যাটেড: [%20s]\n", name);   // ডানে সাজানো
    
    return 0;
}
```

---

## string.h লাইব্রেরি ফাংশন

```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[50] = "Hello";
    char str2[50] = "World";
    char str3[50];
    
    // strlen: দৈর্ঘ্য (নাল ক্যারেক্টার ছাড়া)
    printf("strlen(\"%s\") = %zu\n", str1, strlen(str1));  // 5
    
    // strcpy: কপি করা
    strcpy(str3, str1);
    printf("strcpy: str3 = %s\n", str3);  // Hello
    
    // strncpy: নিরাপদ কপি (সর্বোচ্চ n অক্ষর)
    strncpy(str3, str2, sizeof(str3) - 1);
    str3[sizeof(str3) - 1] = '\0';        // নাল নিশ্চিত
    printf("strncpy: str3 = %s\n", str3); // World
    
    // strcat: জোড়া লাগানো (concatenation)
    strcpy(str1, "Hello");
    strcat(str1, " ");
    strcat(str1, "World");
    printf("strcat: %s\n", str1);         // Hello World
    
    // strncat: নিরাপদ জোড়া
    char dest[20] = "Hi";
    strncat(dest, " there!", sizeof(dest) - strlen(dest) - 1);
    printf("strncat: %s\n", dest);
    
    // strcmp: তুলনা (0 = সমান, <0 = ছোট, >0 = বড়)
    printf("strcmp(\"abc\", \"abc\") = %d\n", strcmp("abc", "abc"));   // 0
    printf("strcmp(\"abc\", \"abd\") = %d\n", strcmp("abc", "abd"));   // <0
    printf("strcmp(\"abd\", \"abc\") = %d\n", strcmp("abd", "abc"));   // >0
    
    // strncmp: প্রথম n অক্ষর তুলনা
    printf("strncmp(\"Hello\", \"Help\", 3) = %d\n", 
           strncmp("Hello", "Help", 3));  // 0 (প্রথম ৩টি সমান)
    
    // strchr: অক্ষর খোঁজা (প্রথম occurrence)
    char *pos = strchr("Hello World", 'o');
    if (pos) printf("'o' পাওয়া গেছে পজিশনে: %ld\n", pos - "Hello World");
    
    // strstr: সাবস্ট্রিং খোঁজা
    char *sub = strstr("Hello World", "World");
    if (sub) printf("\"World\" পাওয়া গেছে: %s\n", sub);
    
    // strtok: টোকেনে ভাগ করা
    char sentence[] = "আমি বাংলায় কোড করি";
    char *token = strtok(sentence, " ");
    while (token != NULL) {
        printf("টোকেন: %s\n", token);
        token = strtok(NULL, " ");
    }
    
    return 0;
}
```

---

## নিজে স্ট্রিং ফাংশন তৈরি

```c
#include <stdio.h>

// নিজের strlen
int myStrlen(const char *str) {
    int len = 0;
    while (str[len] != '\0') {
        len++;
    }
    return len;
}

// নিজের strcpy
void myStrcpy(char *dest, const char *src) {
    int i = 0;
    while (src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    dest[i] = '\0';  // নাল টার্মিনেটর
}

// নিজের strcmp
int myStrcmp(const char *s1, const char *s2) {
    while (*s1 && (*s1 == *s2)) {
        s1++;
        s2++;
    }
    return *(unsigned char *)s1 - *(unsigned char *)s2;
}

// স্ট্রিং উল্টো করা
void reverse(char *str) {
    int len = myStrlen(str);
    for (int i = 0; i < len / 2; i++) {
        char temp = str[i];
        str[i] = str[len - 1 - i];
        str[len - 1 - i] = temp;
    }
}

// বড় হাতের অক্ষরে রূপান্তর
void toUpper(char *str) {
    for (int i = 0; str[i]; i++) {
        if (str[i] >= 'a' && str[i] <= 'z') {
            str[i] = str[i] - 32;  // 'a'-'A' = 32
        }
    }
}

// পালিন্ড্রোম চেক
int isPalindrome(const char *str) {
    int left = 0, right = myStrlen(str) - 1;
    while (left < right) {
        if (str[left] != str[right]) return 0;
        left++;
        right--;
    }
    return 1;
}

int main() {
    char str[] = "Hello";
    
    printf("দৈর্ঘ্য: %d\n", myStrlen(str));
    
    char copy[50];
    myStrcpy(copy, str);
    printf("কপি: %s\n", copy);
    
    reverse(str);
    printf("উল্টো: %s\n", str);
    
    char word[] = "hello";
    toUpper(word);
    printf("বড় হাত: %s\n", word);
    
    printf("\"madam\" পালিন্ড্রোম? %s\n", isPalindrome("madam") ? "হ্যাঁ" : "না");
    printf("\"hello\" পালিন্ড্রোম? %s\n", isPalindrome("hello") ? "হ্যাঁ" : "না");
    
    return 0;
}
```

---

## স্ট্রিং ও সংখ্যা রূপান্তর

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // স্ট্রিং → সংখ্যা
    int num1 = atoi("42");              // string to int
    float num2 = atof("3.14");          // string to float
    long num3 = atol("1234567890");     // string to long
    
    printf("atoi: %d\n", num1);
    printf("atof: %f\n", num2);
    printf("atol: %ld\n", num3);
    
    // সংখ্যা → স্ট্রিং
    char buffer[50];
    sprintf(buffer, "%d", 42);
    printf("sprintf: %s\n", buffer);
    
    sprintf(buffer, "%.2f", 3.14159);
    printf("sprintf float: %s\n", buffer);
    
    // strtol: বেস সহ রূপান্তর
    long hex = strtol("FF", NULL, 16);    // হেক্সাডেসিমাল
    long bin = strtol("1010", NULL, 2);   // বাইনারি
    long oct = strtol("17", NULL, 8);     // অক্টাল
    
    printf("0xFF = %ld\n", hex);   // 255
    printf("1010₂ = %ld\n", bin);  // 10
    printf("17₈ = %ld\n", oct);    // 15
    
    return 0;
}
```

---

## স্ট্রিং অ্যারে (Array of Strings)

```c
#include <stdio.h>

int main() {
    // পদ্ধতি ১: 2D char অ্যারে
    char fruits[3][20] = {
        "আম",
        "কলা",
        "আপেল"
    };
    
    // পদ্ধতি ২: পয়েন্টার অ্যারে
    const char *colors[] = {"লাল", "সবুজ", "নীল", "হলুদ"};
    int numColors = sizeof(colors) / sizeof(colors[0]);
    
    printf("ফলের তালিকা:\n");
    for (int i = 0; i < 3; i++) {
        printf("  %d. %s\n", i + 1, fruits[i]);
    }
    
    printf("\nরঙের তালিকা:\n");
    for (int i = 0; i < numColors; i++) {
        printf("  %d. %s\n", i + 1, colors[i]);
    }
    
    return 0;
}
```

---

## অনুশীলনী

1. একটি স্ট্রিংয়ে কতটি স্বরবর্ণ আছে গণনা করুন
2. দুটি স্ট্রিং অ্যানাগ্রাম কিনা চেক করুন
3. একটি বাক্যের প্রতিটি শব্দ উল্টো করুন
4. সিজার সাইফার এনক্রিপশন তৈরি করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১১: পয়েন্টার](../11-পয়েন্টার/)
