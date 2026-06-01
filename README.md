# EVEN-RSA-CAN-BE-BROKEN
#### This service provides you an encrypted flag. Can you decrypt it with just N & e?
Debemos conectarnos al servido  con el comando:\
**nc verbal-sleep.picoctf.net 58725**\
Y nos sale lo siguiente:

**Welcome!! Looking For the Secret?**

**We have identified a hash: 482c811da5d5b4bc6d497ffa98491e38**

**Enter the password for identified hash:**

Con un hash cracker sacamos la siguiente contraseña:

**password123**

La introducimos y nos sale lo siguiente:

**Correct! You've cracked the MD5 hash with no secret found!**

**Flag is yet to be revealed!! Crack this hash: b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3**

**Enter the password for the identified hash**

Volvemos a utilizar el hash cracker y obtenemos la siguiente contraseña:

**letmein**

La introducimos y nos sale lo siguiente:

**Correct! You've cracked the SHA-1 hash with no secret found!**

**Almost there!! Crack this hash: 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745**

**Enter the password for the identified hash**

Volvemos a utilizar el hash cracker y obtenemos la siguiente contraseña:

**qwerty098**

Introducimos la contraseña y finalmente obtenemos la flag:

**Correct! You've cracked the SHA-256 hash with a secret found.**

**The flag is: picoCTF{UseStr0nG_h@shEs_&PaSswDs!_93e052d7}**

Subimos la flag a picoctf y listo.

<img width="841" height="97" alt="Captura de pantalla 2026-05-31 201921" src="https://github.com/user-attachments/assets/346fc3aa-b580-48ca-86df-8138f0d9d99c" />

