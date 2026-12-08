# EX-8-ADVANCED-ENCRYPTION-STANDARD ALGORITHM
# Aim:
To use Advanced Encryption Standard (AES) Algorithm for a practical application like URL Encryption.

# ALGORITHM:
AES is based on a design principle known as a substitution–permutation.
AES does not use a Feistel network like DES, it uses variant of Rijndael.
It has a fixed block size of 128 bits, and a key size of 128, 192, or 256 bits.
AES operates on a 4 × 4 column-major order array of bytes, termed the state
# PROGRAM:

    #include <stdio.h>
    #include <string.h>
    #include <openssl/evp.h>

    int main()
    {
    unsigned char key[] = "0123456789abcdef";
    unsigned char iv[] = "abcdef9876543210";
    unsigned char url[] = "https://example.com";

    unsigned char encrypted[100], decrypted[100];
    int len, encrypted_len, decrypted_len;

    EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();

    EVP_EncryptInit_ex(ctx, EVP_aes_128_cbc(), NULL, key, iv);
    EVP_EncryptUpdate(ctx, encrypted, &len, url, strlen((char *)url));
    encrypted_len = len;

    EVP_EncryptFinal_ex(ctx, encrypted + len, &len);
    encrypted_len += len;

    printf("Original URL: %s\n", url);

    printf("Encrypted URL: ");
    for (int i = 0; i < encrypted_len; i++)
        printf("%02X", encrypted[i]);

    EVP_DecryptInit_ex(ctx, EVP_aes_128_cbc(), NULL, key, iv);
    EVP_DecryptUpdate(ctx, decrypted, &len, encrypted, encrypted_len);
    decrypted_len = len;

    EVP_DecryptFinal_ex(ctx, decrypted + len, &len);
    decrypted_len += len;

    decrypted[decrypted_len] = '\0';

    printf("\nDecrypted URL: %s\n", decrypted);

    EVP_CIPHER_CTX_free(ctx);

    return 0;
    }


# OUTPUT:
<img width="745" height="742" alt="image" src="https://github.com/user-attachments/assets/0bc5dbc7-8194-4e1a-9a5b-f1f95bc0c3c0" />
<img width="742" height="175" alt="image" src="https://github.com/user-attachments/assets/9ce61c79-296c-4aac-93ec-d7e173d43705" />



# RESULT:
The program is executed successfully.


