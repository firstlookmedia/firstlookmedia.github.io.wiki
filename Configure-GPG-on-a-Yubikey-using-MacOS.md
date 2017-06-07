
The Yubico documentation for using OpenGPG with a yubikey is okay:

* [How to Use YOUR Yubikey with OpenGPG](https://www.yubico.com/support/knowledge-base/categories/articles/use-yubikey-openpgp/)

But there are a few issues when following them on MacOS, however:

1. The `gpg` command flags have single dashes when a double dash is necessary, e.g. `-edit-key` should be `--edit-key`
2. The sub-sections under _"Generating the key on your local system"_ start with "Insert the YubiKey into the USB port.", but that's unnecessary until the final sub-section "To import the key on your YubiKey"
3. The instructions under _"To import the key on your YubiKey"_ don't seem to be accurate

These discrepancies are corrected in the instructions below.

## Preparing your GPG private key

Before starting to configure your Yubikey, do the following:

1\. If you do not have a private key, start with ["To generate an OpenPGP key on your local system"](https://www.yubico.com/support/knowledge-base/categories/articles/use-yubikey-openpgp/#generatelocal) in the Yubico documentation

2\. If you plan on using the Yubikey for SSH, consult the authentication subkey documentation here:

  * [Add a GPG authentication subkey to use SSH with a Yubikey](Add-a-GPG-authentication-subkey-to-use-SSH-with-a-Yubikey)
  * [Configure SSH to use a Yubikey as a private key](Configure-SSH-to-use-a-Yubikey-as-a-private-key)

3\. __Make a BACKUP__ of your private key

  * The instructions in this guide will permanently remove your private key from your machine
  * If you lose the Yubikey, you will absolutely need a backup

4\. Create Access and Admin PINs for your Yubikey.  ( Instructions follow. )

## Creatinging Access and Admin PINs

A Yubikey has 2 alphanumeric PINs, one for accessing and one for administering the device.

1. Acces PIN - You enter this PIN when trying to decrypt an email or file using the private key
1. Admin PIN - You enter this to configure the Yubikey or to reset the Access PIN

You can keep our PINs relatively short since 3 incorrect attempts will block further attempts.

Personally, I used a short 1990s-esque password for my Access PIN so it's easier and less conspicuous to type than 6 digits, and then use a longer, more modern multi-word passphrase for my admin key.

It's also important to know the following before proceeding:

* __Access PINs__

  * Must be 6 characters long
  * The default PIN is `123456`
  * If you incorrectly enter the PIN 3 times, you'll need the Admin PIN to reset the PIN

* __Admin PINs__

  * Must be 8 characters long
  * The default Admin PIN is `12345678`
  * If you incorrectly enter the Admin PIN 3 times, you'll need to reset the OpenGPG Applet on the yubikey
      * See: [Resetting the OpenPGP Applet](https://www.yubico.com/support/knowledge-base/categories/articles/reset-applet-yubikey/#resetapplet)
      * __Note:__ This will wipe your GPG private key and require a restore from your backup!


## Preparing the Yubikey

- Inserting your Yubikey into your machine

- Run `gpg --card-edit`:

```
$ gpg --card-edit

Application ID ...: D27600095060492670000
Version ..........: 2.1
Manufacturer .....: Yubico
Serial number ....: 045938285
Name of cardholder: [not set]
Language prefs ...: [not set]
Sex ..............: unspecified
URL of public key : [not set]
Login data .......: [not set]
Signature PIN ....: not forced
Key attributes ...: 2048R 2048R 2048R
Max. PIN lengths .: 127 127 127
PIN retry counter : 3 0 3
Signature counter : 0
Signature key ....: [none]
Encryption key....: [none]
Authentication key: [none]
General key info..: [none]
```

- Enable admin commands with `admin`:

```
gpg/card> admin
Admin commands are allowed
```

#### Setting the Admin and Access PINs

__Enter the PIN Menu__

- Enter `passwd`:

```
gpg/card> passwd
gpg: OpenPGP card no. D2760001240102010006047073050000 detected
```

__Change the Admin PIN__

- Enter `3` to change the Admin PIN.

You will be prompted with:

* `Please enter the Admin PIN` - Enter the current Admin PIN, default: `12345678`
* `New Admin PIN` - Enter your new Admin PIN
* `Repeat this PIN` - Repease your new Admin PIN

_Remember: The Access PIN must be 8 characters long_

```
1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 3
PIN changed.
```

__Change the Access PIN__

* Enter `1` to change the Access PIN.

You will be prompted with:

* `Please enter the PIN`- Enter the current Access PIN, default: `123456`
* `New PIN` - Enter your new Access PIN
* `Repeat this PIN` - Repeat your Access PIN

_Remember: The Access PIN must be 6 characters long_

```
1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? 1
PIN changed.
```

__Exit Password Menu__

- Enter `Q`:

```
1 - change PIN
2 - unblock PIN
3 - change Admin PIN
4 - set the Reset Code
Q - quit

Your selection? Q
```

- Enter `quit`:

```
gpg/card> quit
```

## Moving the GPG Private keys to the Yubikey

During the key-to-card phase, you will be prompted for your yubikey Admin PIN and your gpg key passphrase.

Be prepared and read the prompts carefully.

- Enter `gpg --edit-key ${KEY_ID}`:

```
$ gpg --edit-key ACFCFF32
gpg (GnuPG/MacGPG2) 2.0.30; Copyright (C) 2015 Free Software Foundation, Inc.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Secret key is available.

pub  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21  usage: SC
                     trust: ultimate      validity: ultimate
sub  4096R/66203016  created: 2016-12-21  expires: 2017-12-21  usage: E
sub  4096R/D0C10199  created: 2016-12-21  expires: 2017-12-21  usage: A
[ultimate] (1). elite hacker <lit@example.com>
```

- Enter `toggle` to enable secret key functions:

```
gpg> toggle

sec  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21
                     card-no: 0006 04707305
ssb  4096R/66203016  created: 2016-12-21  expires: never
                     card-no: 0006 04707305
ssb  4096R/D0C10199  created: 2016-12-21  expires: never
                     card-no: 0006 04707305
(1)  elite hacker <lit@example.com>
```

- Move the primary key using `keytocard`:

```
gpg> keytocard
Really move the primary key? (y/N) y
Signature key ....: [none]
Encryption key....: [none]
Authentication key: [none]
```

- Enter `1` to select the signature key slot on the yubikey:

```
Please select where to store the key:
   (1) Signature key
   (3) Authentication key
Your selection? 1
```

- Enter `key 1` to select the encryption subkey ( notice the `*` in the output ):

```
gpg> key 1

sec  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21
ssb* 4096R/66203016  created: 2016-12-21  expires: never
ssb  4096R/D0C10199  created: 2016-12-21  expires: never
(1)  elite hacker <lit@example.com>
```

- Move the encryption subkey using `keytocard`:

```
gpg> keytocard
Signature key ....: 900D 7E7C 490E 04E6 8CBD  ABC5 EB9F F5EF ACFC FF32
Encryption key....: 89AD 16C1 5567 49A0 C93C  D25F 36A6 76C8 6620 3016
Authentication key: FB99 96B1 5FD3 E707 DD2B  42B9 9D35 D9AB D0C1 0199
```

- Enter `2` to select the encryption slot on the yubikey:

```
Please select where to store the key:
   (2) Encryption key
Your selection? 2
```

- Enter `key 1` to __deselect__ the encryption key:

```
gpg> key 1

sec  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21
ssb  4096R/66203016  created: 2016-12-21  expires: never
ssb  4096R/D0C10199  created: 2016-12-21  expires: never
(1)  elite hacker <lit@example.com>
```

- Enter `key 2` to __select__ the authentication key:

```
gpg> key 2

sec  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21
                     card-no: 0006 04707305
ssb  4096R/66203016  created: 2016-12-21  expires: never
                     card-no: 0006 04707305
ssb* 4096R/D0C10199  created: 2016-12-21  expires: never
                     card-no: 0006 04707305
(1)  elite hacker <lit@example.com>
```

- Move the authetication subkey using `keytocard`:

```
gpg> keytocard
Signature key ....: 900D 7E7C 490E 04E6 8CBD  ABC5 EB9F F5EF ACFC FF32
Encryption key....: 89AD 16C1 5567 49A0 C93C  D25F 36A6 76C8 6620 3016
Authentication key: FB99 96B1 5FD3 E707 DD2B  42B9 9D35 D9AB D0C1 0199
```

- Enter `3` to select the encryption slot on the yubikey:

```
Please select where to store the key:
   (3) Authentication key
Your selection? 3
```

- Save the yubikey changes using `save`:

```
gpg> save
```

#### Confirming the Card Status

Run `gpg --card-status` and ensure that there is a Signature key, an Encryption key, and (optionally) an Authentication key.

```
$ gpg --card-status
Application ID ...: D2760001240102010006047073050000
Version ..........: 2.1
Manufacturer .....: Yubico
Serial number ....: 04707305
Name of cardholder: [not set]
Language prefs ...: [not set]
Sex ..............: unspecified
URL of public key : [not set]
Login data .......: [not set]
Signature PIN ....: not forced
Key attributes ...: 4096R 4096R 4096R
Max. PIN lengths .: 127 127 127
PIN retry counter : 3 0 3
Signature counter : 0
Signature key ....: 900D 7E7C 490E 04E6 8CBD  ABC5 EB9F F5EF ACFC FF32
      created ....: 2016-12-21 17:48:12
Encryption key....: 89AD 16C1 5567 49A0 C93C  D25F 36A6 76C8 6620 3016
      created ....: 2016-12-21 17:48:12
Authentication key: FB99 96B1 5FD3 E707 DD2B  42B9 9D35 D9AB D0C1 0199
      created ....: 2016-12-21 20:10:59
General key info..: pub  4096R/ACFCFF32 2016-12-21 elite hacker <lit@example.com>
sec>  4096R/ACFCFF32  created: 2016-12-21  expires: 2017-12-21
                      card-no: 0006 04707305
ssb>  4096R/66203016  created: 2016-12-21  expires: 2017-12-21
                      card-no: 0006 04707305
ssb>  4096R/D0C10199  created: 2016-12-21  expires: 2017-12-21
                      card-no: 0006 04707305
```


## Resetting Your Yubikey

If you mess up and lock your yubikey, it's okay; You aren't the first person to have to start over.

Yubico has reasonable documentation on clearing and resetting the yubikey here:

* [How to Reset Your Applet on your Yubikey](https://www.yubico.com/support/knowledge-base/categories/articles/reset-applet-yubikey/)


## Yubikey and SSH

If you want to use your Yubikey as an SSH private key, follow the instructions here:

  * [Configure SSH to use a Yubikey as a private key](Configure-SSH-to-use-a-Yubikey-as-a-private-key)


# Notes

This documentation was written using:

* MacOS with GPG Suite 2016.10 with gpg v2.0.30
* [Yubikey 4 or Yubikey 4 Nano](https://www.yubico.com/products/yubikey-hardware/yubikey4/)
