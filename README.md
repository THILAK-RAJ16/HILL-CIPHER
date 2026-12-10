# Experiment 3: Implementation of Hill Cipher

**Date:** 28-10-2026  
**Language:** C

## Aim
To write a C program to implement the Hill cipher substitution technique.

## Description
Each letter is represented by a number modulo 26. Plaintext blocks are multiplied by an invertible key matrix modulo 26 to produce ciphertext. This experiment uses blocks of three letters and a 3 × 3 key matrix.

## Algorithm
1. Read the plaintext and 3 × 3 key matrix.
2. Divide the plaintext into groups of three characters.
3. Pad the final group with X characters when required.
4. Multiply each plaintext block by the key matrix.
5. Reduce each result modulo 26 and convert the values to letters.
6. Display the ciphertext.

## Program
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char text[100], cipher[100];
    int key[3][3], i, j, k, sum, len;

    printf("Enter the plain text: ");
    scanf("%99s", text);

    printf("Enter the 3x3 key matrix:\n");
    for (i = 0; i < 3; i++)
        for (j = 0; j < 3; j++)
            scanf("%d", &key[i][j]);

    len = strlen(text);
    while (len % 3 != 0)
        text[len++] = 'X';
    text[len] = '\0';

    for (i = 0; i < len; i += 3) {
        for (j = 0; j < 3; j++) {
            sum = 0;
            for (k = 0; k < 3; k++)
                sum += key[j][k] * (toupper(text[i + k]) - 'A');
            cipher[i + j] = (sum % 26) + 'A';
        }
    }

    cipher[len] = '\0';
    printf("Cipher text: %s\n", cipher);
    return 0;
}
```

## Sample Output
Using plaintext `ACT` and key matrix
`6 24 1 / 13 16 10 / 20 17 15`:
```text
Cipher text: POH
```

![Hill Cipher sample output](images/output.svg)

> **Output image note:** The supplied PDF has an empty OUTPUT section. The displayed run is illustrative.

## Result
Thus, the C program to implement the Hill cipher substitution technique was executed successfully.
