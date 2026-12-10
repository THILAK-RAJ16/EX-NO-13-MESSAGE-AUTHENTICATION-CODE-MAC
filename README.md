# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \):
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:

```c
#include <stdio.h>
#include <string.h>
#include <openssl/sha.h>

void readLine(char *text, int size)
{
    if (fgets(text, size, stdin) != NULL)
        text[strcspn(text, "\r\n")] = '\0';
    else
        text[0] = '\0';
}

int main()
{
    char message[256], key[128];
    char combined[384], receivedMAC[65], calculatedMAC[65];
    unsigned char digest[SHA256_DIGEST_LENGTH];
    int i;

    printf("Enter Message: ");
    readLine(message, sizeof(message));
    printf("Enter Secret Key: ");
    readLine(key, sizeof(key));

    snprintf(combined, sizeof(combined), "%s%s", key, message);
    SHA256((unsigned char *)combined, strlen(combined), digest);

    for (i = 0; i < SHA256_DIGEST_LENGTH; i++)
        sprintf(calculatedMAC + (i * 2), "%02x", digest[i]);
    calculatedMAC[64] = '\0';

    printf("\nGenerated MAC: %s", calculatedMAC);
    printf("\nEnter received MAC: ");
    readLine(receivedMAC, sizeof(receivedMAC));

    if (strcmp(calculatedMAC, receivedMAC) == 0)
        printf("\nMAC Verification: Successful. Message is authentic and unchanged.\n");
    else
        printf("\nMAC Verification: Failed. Message may be modified or key is incorrect.\n");

    return 0;
}
```

## Output:

![Program output](images/output.svg)

## Result:
The program is executed successfully.
