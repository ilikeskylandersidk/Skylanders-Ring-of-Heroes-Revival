# Setup guide: use your own game files

> **Draft.** You can't follow this all the way yet, because the server code and the tool that prepares your files are not published. It describes the setup that works on my one test phone. Nobody has tried it from scratch.

You don't need a cracked or modified app. The game stays exactly as it was installed. What changes is where it connects: to a server on your own PC instead of the official servers, which are gone.

## Before you start

- **Don't use Android 13 or newer.** My test phone came with Android 13, and the game crashed constantly. It works on the same phone with Android 11. I haven't tested Android 12, so don't count on it. Turn off automatic system updates so the phone stays on Android 11.
- **Rooting usually wipes the phone.** It can also stop banking and payment apps from working. Use a spare phone and back it up first.
- **While you play, the phone has no other internet.** Only the game's addresses work, and they go to your PC.
- **Only use this at home.** Don't open the server's ports to the internet.

## What you need

- An ARM64 Android phone with an unlockable bootloader, running **Android 11**. BlueStacks does not work.
- A Windows PC and a USB data cable.
- Python 3, with `pip install pycryptodome pillow`.
- Google's Android platform tools (`adb`).
- [gnirehtet](https://github.com/Genymobile/gnirehtet), which sends the phone's connection through the PC over USB.
- OpenSSL (included with Git for Windows).
- **Your own copy of the game, version 2.0.12, and its downloaded data.** I don't provide these, link to them or help find them.

## 1. Prepare the phone

1. Unlock the bootloader and root the phone with [Magisk](https://github.com/topjohnwu/Magisk), following the instructions for your exact model.
2. Turn on USB debugging and check that `adb devices` lists the phone.
3. Install your copy of the game.
4. The game closes itself if it can see that the phone is rooted. My test phone hides root from this one app, using Magisk's DenyList together with the Shamiko module.

## 2. Collect your game data

On a phone where the game has finished downloading, the data is here:

```
/sdcard/Android/data/com.com2us.slroh.normal.freefull.google.global.android.common/files/
```

Copy the `Table` and `bundle` folders to your PC. They are about 1 GB, and they must come from the same version as your app. Data from the iOS version or an older version crashes the game in town.

## 3. Make your own certificate

The game only talks to servers it trusts, so your phone has to trust your PC. Run these in Git Bash:

```bash
export MSYS_NO_PATHCONV=1
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -keyout root.key -out root.pem -subj "/CN=ROH Local CA" -addext "basicConstraints=critical,CA:TRUE"
openssl req -newkey rsa:2048 -nodes -keyout server.key -out server.csr -subj "/CN=qpyou.cn"
printf 'subjectAltName=DNS:*.qpyou.cn,DNS:qpyou.cn,DNS:*.withhive.com,DNS:aas.com2us.net\nbasicConstraints=CA:FALSE\nextendedKeyUsage=serverAuth\n' > san.txt
openssl x509 -req -in server.csr -CA root.pem -CAkey root.key -CAcreateserial -days 800 -extfile san.txt -out server.pem
cat server.pem root.pem > fullchain.pem
openssl x509 -in root.pem -noout -subject_hash_old
```

The last command prints a short code, such as `3f895115`. Copy `root.pem` to a new file named with that code plus `.0`, for example `3f895115.0`. Put it in a small Magisk module at `system/etc/security/cacerts/`, install the module and restart the phone.

**Never share `root.key`, and never install a certificate someone else made.** Whoever has that key could read your phone's private traffic. Remove the module when you stop playing.

## 4. Start everything

On the PC, start these three programs and leave them running:

1. The game server, `https_log.py` (port 443).
2. The address redirector, `dns_redirect.py` (port 53).
3. The USB connection: `gnirehtet relay`

Then connect the phone:

```
gnirehtet start -d 10.0.2.2
```

Accept the VPN message on the phone and open the game. A new player should see the opening movie, then Master Eon asking for a name.

To get normal internet back, turn off the gnirehtet VPN on the phone.

## If it doesn't work

| What you see | What to check |
| --- | --- |
| Can't connect | Are all three PC programs running, and is the VPN on? |
| Closes right after opening | The game may be detecting root (step 1). |
| Stuck on the title screen | Is the certificate module on, and does its file name match your code? |
| Crashes constantly | Is the phone on Android 13 or newer? Use Android 11. |
| Crashes when entering town | Does the data version match the app version? |

## Please don't

Don't post game files, download links or your own certificate keys in issues.
