
If you would like to use a Yubikey as a hardware SSH key, you need to ensure that your GPG key has an authentication subkey.

This guide explains how to check for an authentication subkey, and add one if needed.

## Checking for an Existing Authentication Subkey

You will need the KEY_ID of your private key.  You can get this by running `gpg -K`:

```
$ gpg -K
/Users/haxor/.gnupg/secring.gpg
-------------------------------
sec>  4096R/ACFCFF32 2016-12-21 [expires: 2017-12-21]
uid                  elite hacker <lit@example.com>
ssb>  4096R/66203016 2016-12-21
ssb>  4096R/D0C10199 2016-12-21
```

In this case, the KEY_ID is `ACFCFF32`.

Next, You should check to see if you have an exiting authentication keys by running `gpg --edit-key ${KEY_ID}`.

Look for a line beginning with `sub` and ending with `usage: A`.

If you don't see a line like that, then you don't have an authentication key and need to add one.


__This version HAS an authentication subkey:__

```
$ gpg --expert --edit-key ACFCFF32
gpg (GnuPG/MacGPG2) 2.0.30; Copyright (C) 2015 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Secret key is available.

pub  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21  usage: SC
                     trust: ultimate      validity: ultimate
sub  4096R/66203016  created: 2016-12-21  expires: 2017-12-21  usage: E
sub  4096R/C5FB8D7D  created: 2017-12-21  expires: 2017-12-21  usage: A
[ultimate] (1). elite hacker <lit@example.com>
```

__This version DOES NOT HAVE an authentication subkey:__

```
$ gpg --edit-key ACFCFF32
gpg (GnuPG/MacGPG2) 2.0.30; Copyright (C) 2015 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Secret key is available.

pub  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21  usage: SC
                     trust: ultimate      validity: ultimate
sub  4096R/66203016  created: 2016-12-21  expires: 2017-12-21  usage: E
[ultimate] (1). lit hacker <lit@example.com>
```

#### Adding an Authentication Key

Edit your private key in export mode with `gpg --edit-key --expert`:

```
$ gpg --expert --edit-key ACFCFF32
gpg (GnuPG/MacGPG2) 2.0.30; Copyright (C) 2015 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Secret key is available.

pub  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21  usage: SC
                     trust: ultimate      validity: ultimate
sub  4096R/66203016  created: 2016-12-21  expires: 2017-12-21  usage: E
[ultimate] (1). elite hacker <lit@example.com>
```

- Call `addkey`:

```
gpg> addkey
Key is protected.

You need a passphrase to unlock the secret key for
user: "elite hacker <lit@example.com>"
4096-bit RSA key, ID ACFCFF32, created 2016-12-21
```

- Enter `8` to select key type `RSA (set your own capabilities)`:

```
Please select what kind of key you want:
   (3) DSA (sign only)
   (4) RSA (sign only)
   (5) Elgamal (encrypt only)
   (6) RSA (encrypt only)
   (7) DSA (set your own capabilities)
   (8) RSA (set your own capabilities)
Your selection? 8
```

_Note: If you forget the `--expert` flag when calling `gpg --edit-key`, you will not have the correct options above._

__Configure Key Capabilities__

Next you'll disable the sign and encrypt capability and enable the authentication capability for the key.

- Enter `S` to disable the signing capability:

```
Possible actions for a RSA key: Sign Encrypt Authenticate
Current allowed actions: Sign Encrypt

   (S) Toggle the sign capability
   (E) Toggle the encrypt capability
   (A) Toggle the authenticate capability
   (Q) Finished

Your selection? S
```

- Enter `E` to disable the encrypt capability:

```
Possible actions for a RSA key: Sign Encrypt Authenticate
Current allowed actions: Encrypt

   (S) Toggle the sign capability
   (E) Toggle the encrypt capability
   (A) Toggle the authenticate capability
   (Q) Finished

Your selection? E
```

- Enter `A` to enable the authentication capability:

```
Possible actions for a RSA key: Sign Encrypt Authenticate
Current allowed actions:

   (S) Toggle the sign capability
   (E) Toggle the encrypt capability
   (A) Toggle the authenticate capability
   (Q) Finished

Your selection? A
```

At this point you should see `Current allowed actions: Authenticate` in the output.

- Enter `Q` to quit:

```
Possible actions for a RSA key: Sign Encrypt Authenticate
Current allowed actions: Authenticate

   (S) Toggle the sign capability
   (E) Toggle the encrypt capability
   (A) Toggle the authenticate capability
   (Q) Finished

Your selection? Q
```

__Configure Key Size and Expiration__

Next you will now be prompted to specify the size and expiration date of the authentication key.

- Enter `4096` for the key size:

```
RSA keys may be between 1024 and 4096 bits long.
What keysize do you want? (2048) 4096
Requested keysize is 4096 bits
```

- Enter `1y` for the expiration date:

```
Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
Key is valid for? (0) 1y
```

- Enter `y` to confirm the expiration date:

```
Key expires at Thu Dec 21 15:12:21 2017 EST
Is this correct? (y/N) y
```

- Enter `y` to really create the key:

```
Really create? (y/N) y
We need to generate a lot of random bytes. It is a good idea to perform
some other action (type on the keyboard, move the mouse, utilize the
disks) during the prime generation; this gives the random number
generator a better chance to gain enough entropy.
```

- Enter `save` to save the authentication key:

```
gpg> save
```

__Inspect the Created Key__

The final output should look something like this, notice the `usage: A`:

```
pub  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21  usage: SC
                     trust: ultimate      validity: ultimate
sub  4096R/66203016  created: 2016-12-21  expires: 2017-12-21  usage: E
sub  4096R/D0C10199  created: 2016-12-21  expires: 2017-12-21  usage: A
[ultimate] (1). elite hacker <lit@example.com>
```


# Notes

This documentation was written using:

* MacOS with GPG Suite 2016.10 with gpg v2.0.30
* [Yubikey 4 or Yubikey 4 Nano](https://www.yubico.com/products/yubikey-hardware/yubikey4/)


