# Homework 15
# Пояснение:
Слова в строке разделены пробелами. Знак препинания располагается сразу после буквы, и за ним следует пробел. Все задания выполняются над введённой пользователем строкой.
# Вариант 10. Подсчёт заданного слова.
Составить программу, которая определяет, сколько раз во введённой строке встречается слово, заданное пользователем.
```c
#define _CRT_SECURE_NO_DEPRECATE

#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include <locale.h>

int is_punct_char(unsigned char ch) {
    return ispunct(ch) != 0;
}

int main(void) {
    char str[512];
    char target[128];

    setlocale(LC_ALL, "RU");
    printf("Введите строку: ");
    if (fgets(str, sizeof(str), stdin) == NULL) {
        return 1;
    }
    str[strcspn(str, "\n")] = '\0';

    printf("Введите искомое слово: ");
    if (scanf("%127s", target) != 1) {
        return 1;
    }

    int count = 0;
    char* p = str;

    while (*p != '\0') {
        while (*p == ' ') {
            p++;
        }
        if (*p == '\0') {
            break;
        }

        char* start = p;
        while (*p != '\0' && *p != ' ') {
            p++;
        }

        char* end = p;
        while (end > start && is_punct_char((unsigned char)*(end - 1))) {
            end--;
        }

        size_t len = (size_t)(end - start);
        if (len == strlen(target) && strncmp(start, target, len) == 0) {
            count++;
        }
    }

    printf("Слово \"%s\" встречается %d раз(а).\n", target, count);
    return 0;
}
```
# Информация о разработчике
Есин Александр бИЦТ-261
