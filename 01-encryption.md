# 1 Practical encryption: locking a file and opening it

Encryption in the first level was an idea. Here you lock a file yourself, open it, and see what happens when the password is wrong.  

The value is understanding the difference between encryption, encoding and a hash from an experiment rather than a definition.  

## Two tools

`openssl enc` encrypts a file with a password, and `gpg` does the same job in a different format. Both take data and produce bytes that mean nothing until someone types the right password.  

## The lab

### Step 1: encrypt a file

```
printf 'secret line\n' > plain.txt
openssl enc -aes-256-cbc -pbkdf2 -salt -pass pass:test123 -in plain.txt -out enc.bin
ls -l enc.bin
```

`-aes-256-cbc` picks the algorithm, `-pbkdf2` picks how the key is derived from the password, `-salt` adds a random value so the same file does not produce the same output, and `-pass` gives the password.  

Real output:  

```
-rw-r--r-- 1 sandbox sandbox 32 Dec 15 08:31 enc.bin
```

The original was 12 bytes and the result is 32.  

What this proves: encryption adds data, so the size grows rather than shrinks, and the extra bytes are the salt and the padding.  

### Step 2: decrypt it

```
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:test123 -in enc.bin
```

`-d` means decrypt.  

Real output:  

```
secret line
```

What this proves: encryption reverses when you hold the password, which is the difference between it and a hash, which never reverses.  

### Step 3: try a wrong password

```
openssl enc -d -aes-256-cbc -pbkdf2 -pass pass:wrong -in enc.bin
```

Real output:  

```
bad decrypt
804BDBB71D7F0000:error:1C800064:Provider routines:ossl_cipher_unpadblock:bad decrypt
```

What this proves: the file did not open, and the message does not say the password is wrong. It says decryption failed, and the difference matters because the tool never knows the right password to compare against.  

### Step 4: do the same with another tool

```
gpg --batch --yes --passphrase test123 -c -o gpg.bin plain.txt
ls -l gpg.bin
gpg --batch --yes --passphrase test123 -d gpg.bin
```

`-c` means symmetric encryption with a password and `-d` means decrypt.  

Real output:  

```
-rw-r--r-- 1 sandbox sandbox 91 Dec 15 08:31 gpg.bin
```

```
gpg: AES256.CFB encrypted data
gpg: encrypted with 1 passphrase
secret line
```

What this proves: gpg writes the algorithm details inside the file, and the size is larger than openssl because of that metadata.  

And one important difference: gpg computes an integrity check before encrypting so tampering is detected, while `openssl enc` alone does not.  

## Wrong ideas

Encryption stops anyone reading the file forever. It stops them until someone knows the password or attacks it, and a weak password makes strong encryption worthless.  

A small encrypted file holds little data. The size grows, because encryption adds a salt, padding and metadata.  

## What will differ on your machine

The sizes and names. What stays is that an encrypted file is meaningless without the password.  

## Something that makes a difference

Encrypt a file on a machine that is not yours and keep the password off that machine. The encrypted file and the password sitting together are not encryption.  
