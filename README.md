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
```
#include <stdio.h>

// Function to calculate (a^b) % P
long long int power(long long int a, long long int b, long long int P)
{
    long long int result = 1;

    a = a % P;

    while (b > 0)
    {
        if (b % 2 == 1)
        {
            result = (result * a) % P;
        }

        b = b / 2;
        a = (a * a) % P;
    }

    return result;
}

int main()
{
    long long int P, G, x, a, y, b, ka, kb;

    printf("\n***** Diffie-Hellman Key Exchange Algorithm *****\n\n");

    // Get prime number P
    printf("Enter the value of P: ");
    scanf("%lld", &P);

    printf("The value of P: %lld\n", P);

    // Get primitive root G
    printf("Enter the value of G (Primitive root of P): ");
    scanf("%lld", &G);

    printf("The value of G: %lld\n\n", G);

    // Alice chooses private key
    a = 4;
    printf("The private key a for Alice: %lld\n", a);

    // Alice generates public key
    x = power(G, a, P);
    printf("The public key of Alice: %lld\n", x);

    // Bob chooses private key
    b = 3;
    printf("The private key b for Bob: %lld\n", b);

    // Bob generates public key
    y = power(G, b, P);
    printf("The public key of Bob: %lld\n\n", y);

    // Alice generates secret key
    ka = power(y, a, P);

    // Bob generates secret key
    kb = power(x, b, P);

    printf("Secret key for Alice is: %lld\n", ka);
    printf("Secret key for Bob is: %lld\n", kb);

    return 0;
}
```
## Output:


<img width="1458" height="619" alt="image" src="https://github.com/user-attachments/assets/b3aa5091-8247-4d60-beda-3ab9f6850fe0" />


## Result:
  The program is executed successfully

