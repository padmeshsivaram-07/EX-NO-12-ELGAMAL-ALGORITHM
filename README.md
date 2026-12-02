# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```c

#include <stdio.h>

int power(int a, int b, int p)
{
    int result = 1;
    for(int i = 0; i < b; i++)
        result = (result * a) % p;
    return result;
}

int main()
{
    int p = 23, g = 5;
    int x = 6, k = 3;
    int m = 10;

    int y = power(g, x, p);

    printf("Public Key: %d\n", y);

    // Encryption
    int c1 = power(g, k, p);
    int c2 = (m * power(y, k, p)) % p;

    printf("Encrypted Message: (%d, %d)\n", c1, c2);

    // Decryption
    int s = power(c1, x, p);

    int inverse = 1;
    while((s * inverse) % p != 1)
        inverse++;

    int decrypted = (c2 * inverse) % p;

    printf("Decrypted Message: %d\n", decrypted);

    return 0;
}

```

## Output:
<img width="417" height="228" alt="Screenshot 2026-12-02 090038" src="https://github.com/user-attachments/assets/8b7e9260-a51d-4802-9f07-171a6b439496" />

## Result:
The program is executed successfully.
