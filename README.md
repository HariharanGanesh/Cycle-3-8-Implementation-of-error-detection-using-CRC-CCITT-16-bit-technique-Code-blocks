# 8 Implementation of Error Detection Using CRC-CCITT [16-bit] Technique

## 🧠 AIM
To write a program for error detection using the Cyclic Redundancy Check (CRC) technique.

## 🛠️ EQUIPMENTS REQUIRED
1. Personal Computer  
2. C Compiler (`gcc` / Code::Blocks)

## 📋 ALGORITHM
1. Open Code::Blocks application and create a new file.  
2. Type the CRC error detection program.  
3. Save the file with a `.c` extension ([`crc_ccitt.c`](./crc_ccitt.c)).  
4. Build and run the program.  
5. Provide data polynomial values to compute the checksum and codeword, and test error detection by flipping a bit.

## 💻 PROGRAM
> Source File: [`crc_ccitt.c`](./crc_ccitt.c)

```c
#include <stdio.h>
#include <string.h>

#define N ((int)strlen(g))

char t[128], cs[128], g[] = "111";
int a, e, c;

void xor_op(void) {
    for (c = 1; c < N; c++) {
        cs[c] = ((cs[c] == g[c]) ? '0' : '1');
    }
}

void crc(void) {
    for (e = 0; e < N; e++) {
        cs[e] = t[e];
    }
    do {
        if (cs[0] == '1') {
            xor_op();
        }
        for (c = 0; c < N - 1; c++) {
            cs[c] = cs[c + 1];
        }
        cs[c] = t[e++];
    } while (e <= a + N - 1);
    cs[N - 1] = '\0';
}

int main(void) {
    printf("Enter data polynomial: ");
    fflush(stdout);
    if (scanf("%100s", t) != 1) {
        return 1;
    }
    printf("Generator polynomial is: %s\n", g);
    a = (int)strlen(t);
    for (e = a; e < a + N - 1; e++) {
        t[e] = '0';
    }
    t[a + N - 1] = '\0';
    printf("Modified data word (padded): %s\n", t);

    crc();
    printf("Checksum is: %s\n", cs);

    for (e = a; e < a + N - 1; e++) {
        t[e] = cs[e - a];
    }
    t[a + N - 1] = '\0';
    printf("Final codeword is: %s\n", t);

    printf("Test error detection 0(yes) 1(no)?: ");
    fflush(stdout);
    if (scanf("%d", &e) != 1) {
        return 1;
    }
    if (e == 0) {
        int pos;
        printf("Enter position where error is to be inserted: ");
        fflush(stdout);
        if (scanf("%d", &pos) != 1 || pos < 0 || pos >= a + N - 1) {
            printf("Invalid position.\n");
            return 1;
        }
        t[pos] = (t[pos] == '0') ? '1' : '0';
        printf("Erroneous data: %s\n", t);
    }

    crc();
    for (e = 0; (e < N - 1) && (cs[e] != '1'); e++);
    if (e < N - 1) {
        printf("Error detected\n");
    } else {
        printf("No error detected\n");
    }

    return 0;
}
```

## 💻 OUTPUT
![CRC Error Detection Output](./exp8_output.png)

## ✅ RESULT
Thus, the error detection using CRC technique is implemented, compiled, and verified successfully.
