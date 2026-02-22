# 📘 অধ্যায় ১৪: ফাইল ইনপুট/আউটপুট (File I/O)

## ফাইল I/O কেন?

প্রোগ্রাম বন্ধ হলে মেমোরির ডেটা হারিয়ে যায়। ফাইলে ডেটা রাখলে পরে আবার পড়া যায়।

---

## ফাইল অপারেশনের ধাপ

```
১. ফাইল খোলা (fopen)
         ↓
২. পড়া/লেখা (fscanf, fprintf, fread, fwrite)
         ↓
৩. ফাইল বন্ধ (fclose)
```

## ফাইল মোড

| মোড | অর্থ | বিবরণ |
|-----|------|--------|
| `"r"` | Read | পড়া (ফাইল থাকতে হবে) |
| `"w"` | Write | লেখা (আগের ডেটা মুছে যাবে!) |
| `"a"` | Append | শেষে যোগ করা |
| `"r+"` | Read+Write | পড়া ও লেখা (ফাইল থাকতে হবে) |
| `"w+"` | Write+Read | লেখা ও পড়া (আগের ডেটা মুছে যাবে) |
| `"a+"` | Append+Read | শেষে যোগ ও পড়া |
| `"rb"` | Read Binary | বাইনারি মোডে পড়া |
| `"wb"` | Write Binary | বাইনারি মোডে লেখা |

---

## টেক্সট ফাইলে লেখা

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("output.txt", "w");
    
    if (fp == NULL) {
        printf("ফাইল খোলা যায়নি!\n");
        return 1;
    }
    
    // fprintf দিয়ে লেখা (printf এর মতো)
    fprintf(fp, "C প্রোগ্রামিং শিখছি\n");
    fprintf(fp, "নাম: রাহুল\n");
    fprintf(fp, "বয়স: %d\n", 25);
    fprintf(fp, "নম্বর: %.2f\n", 85.5);
    
    // fputs দিয়ে লেখা
    fputs("এটি fputs দিয়ে লেখা\n", fp);
    
    // fputc দিয়ে একটি অক্ষর লেখা
    fputc('!', fp);
    fputc('\n', fp);
    
    fclose(fp);
    printf("ফাইলে লেখা সম্পন্ন!\n");
    
    return 0;
}
```

---

## টেক্সট ফাইল থেকে পড়া

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("output.txt", "r");
    
    if (fp == NULL) {
        printf("ফাইল পাওয়া যায়নি!\n");
        return 1;
    }
    
    // পদ্ধতি ১: fgets দিয়ে লাইন লাইন পড়া (সবচেয়ে নিরাপদ)
    printf("=== fgets ===\n");
    char line[256];
    while (fgets(line, sizeof(line), fp) != NULL) {
        printf("%s", line);
    }
    
    // ফাইলের শুরুতে ফিরে যাওয়া
    rewind(fp);
    
    // পদ্ধতি ২: fscanf দিয়ে ফরম্যাটেড পড়া
    printf("\n=== fscanf ===\n");
    char word[50];
    while (fscanf(fp, "%s", word) != EOF) {
        printf("[%s] ", word);
    }
    printf("\n");
    
    // ফাইলের শুরুতে ফিরে যাওয়া
    rewind(fp);
    
    // পদ্ধতি ৩: fgetc দিয়ে অক্ষর অক্ষর পড়া
    printf("\n=== fgetc ===\n");
    int ch;
    while ((ch = fgetc(fp)) != EOF) {
        putchar(ch);
    }
    
    fclose(fp);
    return 0;
}
```

---

## ফাইলে Append করা

```c
#include <stdio.h>
#include <time.h>

int main() {
    FILE *fp = fopen("log.txt", "a");   // append মোড
    
    if (fp == NULL) {
        printf("ফাইল খোলা যায়নি!\n");
        return 1;
    }
    
    // বর্তমান সময়
    time_t now = time(NULL);
    char *timeStr = ctime(&now);
    
    fprintf(fp, "[%s] প্রোগ্রাম চালানো হয়েছে\n", timeStr);
    
    fclose(fp);
    printf("লগ যোগ করা হয়েছে!\n");
    
    return 0;
}
```

---

## বাইনারি ফাইল (Binary Files)

টেক্সট ফাইল মানুষ পড়তে পারে, বাইনারি ফাইল কম্পিউটার দ্রুত পড়তে পারে।

```c
#include <stdio.h>
#include <string.h>

typedef struct {
    char name[50];
    int age;
    float salary;
} Employee;

// বাইনারি ফাইলে লেখা
void saveEmployees() {
    Employee emps[3] = {
        {"করিম", 30, 50000},
        {"রহিম", 25, 35000},
        {"সুমন", 35, 60000}
    };
    
    FILE *fp = fopen("employees.dat", "wb");
    if (fp == NULL) return;
    
    // fwrite: বাইনারি লেখা
    fwrite(emps, sizeof(Employee), 3, fp);
    
    fclose(fp);
    printf("৩ জন কর্মচারীর তথ্য সংরক্ষণ করা হয়েছে\n");
}

// বাইনারি ফাইল থেকে পড়া
void loadEmployees() {
    Employee emps[3];
    
    FILE *fp = fopen("employees.dat", "rb");
    if (fp == NULL) return;
    
    // fread: বাইনারি পড়া
    int count = fread(emps, sizeof(Employee), 3, fp);
    
    printf("\n%d জন কর্মচারী পড়া হয়েছে:\n", count);
    for (int i = 0; i < count; i++) {
        printf("%s, বয়স: %d, বেতন: %.0f\n",
               emps[i].name, emps[i].age, emps[i].salary);
    }
    
    fclose(fp);
}

int main() {
    saveEmployees();
    loadEmployees();
    return 0;
}
```

---

## ফাইল পজিশনিং

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("test.txt", "w+");
    fprintf(fp, "ABCDEFGHIJ");
    
    // ftell: বর্তমান পজিশন
    printf("বর্তমান পজিশন: %ld\n", ftell(fp));  // 10
    
    // fseek: নির্দিষ্ট পজিশনে যাওয়া
    fseek(fp, 0, SEEK_SET);    // শুরুতে যাওয়া
    fseek(fp, 5, SEEK_SET);    // শুরু থেকে ৫ বাইট পরে
    printf("পজিশন ৫ এ অক্ষর: %c\n", fgetc(fp));  // F
    
    fseek(fp, -2, SEEK_END);   // শেষ থেকে ২ বাইট আগে
    printf("শেষ থেকে ২: %c\n", fgetc(fp));  // I
    
    fseek(fp, -3, SEEK_CUR);   // বর্তমান থেকে ৩ বাইট আগে
    
    // rewind: শুরুতে ফিরে যাওয়া (fseek(fp, 0, SEEK_SET) এর সমান)
    rewind(fp);
    char buf[20];
    fgets(buf, sizeof(buf), fp);
    printf("পুরো: %s\n", buf);
    
    fclose(fp);
    return 0;
}
```

| ফাংশন | অর্থ |
|--------|------|
| `SEEK_SET` | ফাইলের শুরু থেকে |
| `SEEK_CUR` | বর্তমান পজিশন থেকে |
| `SEEK_END` | ফাইলের শেষ থেকে |

---

## ফাইল কপি করা

```c
#include <stdio.h>

int main() {
    FILE *src = fopen("source.txt", "rb");
    FILE *dst = fopen("copy.txt", "wb");
    
    if (src == NULL || dst == NULL) {
        printf("ফাইল খোলা যায়নি!\n");
        return 1;
    }
    
    char buffer[4096];
    size_t bytes;
    
    while ((bytes = fread(buffer, 1, sizeof(buffer), src)) > 0) {
        fwrite(buffer, 1, bytes, dst);
    }
    
    fclose(src);
    fclose(dst);
    printf("ফাইল কপি সম্পন্ন!\n");
    
    return 0;
}
```

---

## এরর হ্যান্ডলিং

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>

int main() {
    FILE *fp = fopen("nonexistent.txt", "r");
    
    if (fp == NULL) {
        printf("এরর কোড: %d\n", errno);
        printf("এরর বার্তা: %s\n", strerror(errno));
        perror("ফাইল খোলায় সমস্যা");
        return 1;
    }
    
    // ferror ও feof
    if (ferror(fp)) {
        printf("ফাইল পড়ায় ত্রুটি!\n");
    }
    
    if (feof(fp)) {
        printf("ফাইলের শেষ পৌঁছেছে\n");
    }
    
    fclose(fp);
    return 0;
}
```

---

## অনুশীলনী

1. একটি প্রোগ্রাম লিখুন যা ছাত্রদের তথ্য ফাইলে সংরক্ষণ ও পড়তে পারে
2. দুটি ফাইল মার্জ করুন
3. একটি ফাইলে শব্দ, লাইন ও অক্ষর গণনা করুন (wc কমান্ডের মতো)
4. বাইনারি ফাইল ব্যবহার করে একটি ফোনবুক তৈরি করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৫: প্রিপ্রসেসর](../15-প্রিপ্রসেসর/)
