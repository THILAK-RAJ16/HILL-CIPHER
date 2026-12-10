# HILL CIPHER

```text
HILL CIPHER
Date: 28/10/2026
EX. NO: 3
AIM: IMPLEMENTATION OF HILL CIPHER
To write a C program to implement the hill cipher substitution techniques.
DESCRIPTION
Each letter is represented by a number modulo 26. Often the simple scheme A=0, B=1...Z=25, is used, but this is not an essential feature of the cipher. To encrypt a message, each block of n letters is multiplied by an invertible n×n matrix, against modulus 26. To decrypt the message, each block is multiplied by the inverse of the matrix used for encryption. The matrix used for encryption is the cipher key, and it should be chosen randomly from the set of invertible n×n matrices (modulo 26).
ALGORITHM
STEP-1: Read the plaintext and key from the user.
STEP-2: Split the plaintext into groups of length three.
STEP-3: Arrange the keyword in a 3×3 matrix.
STEP-4: Multiply the two matrices to obtain the ciphertext of length three.
STEP-5: Combine all these groups to get the complete ciphertext.
PROGRAM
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
OUTPUT
RESULT
Thus, the C program to implement the Hill cipher substitution technique was executed successfully.
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run; the supplied PDF did not include an output screenshot.*
