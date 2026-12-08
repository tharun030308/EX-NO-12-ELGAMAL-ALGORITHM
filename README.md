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
```
#include <stdio.h>

long long power(long long a, long long b, long long p)
{
    long long result = 1;
    while (b > 0)
    {
        if (b % 2 == 1)
            result = (result * a) % p;
        a = (a * a) % p;
        b = b / 2;
    }
    return result;
}

int main()
{
    long long p, g, x, y, m, k, c1, c2, s, decrypted;

    printf("Enter prime number and primitive root: ");
    scanf("%lld %lld", &p, &g);

    printf("Enter private key: ");
    scanf("%lld", &x);

    y = power(g, x, p);

    printf("Public key: (%lld, %lld, %lld)\n", p, g, y);

    printf("Enter message: ");
    scanf("%lld", &m);

    printf("Enter random integer: ");
    scanf("%lld", &k);

    c1 = power(g, k, p);
    c2 = (m * power(y, k, p)) % p;

    printf("Encrypted message: (%lld, %lld)\n", c1, c2);

    s = power(c1, x, p);
    decrypted = (c2 * power(s, p - 2, p)) % p;

    printf("Decrypted message: %lld\n", decrypted);

    return 0;
}
```


## Output:
<img width="407" height="152" alt="image" src="https://github.com/user-attachments/assets/ec6b5f31-3ac1-40b2-9e06-397a65d5f29a" />



## Result:
The program is executed successfully.
