# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```c
#include <stdio.h>

long long power(long long a, long long b, long long P)
{
    long long result = 1;

    for (int i = 0; i < b; i++)
        result = (result * a) % P;

    return result;
}

int main()
{
    long long P, G, x, y, ka, kb;
    long long a = 4, b = 3;

    printf("\n***** Diffie-Hellman Key Exchange Algorithm *****\n");

    printf("\nEnter the value of P: ");
    scanf("%lld", &P);

    printf("The value of P: %lld\n", P);

    printf("Enter the value of G: ");
    scanf("%lld", &G);

    printf("The value of G: %lld\n", G);

    printf("\nThe private key a for Alice: %lld\n", a);
    x = power(G, a, P);

    printf("The private key b for Bob: %lld\n", b);
    y = power(G, b, P);

    ka = power(y, a, P);
    kb = power(x, b, P);

    printf("\nSecret key for Alice is: %lld\n", ka);
    printf("Secret key for Bob is: %lld\n", kb);

    return 0;
}
```
## Output:
<img width="560" height="393" alt="image" src="https://github.com/user-attachments/assets/b85e76c4-9360-41e2-8802-bf77b8d1e40d" />



## Result:
  The program is executed successfully

