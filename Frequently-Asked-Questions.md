- [I have a "JavaScript error" right when I start Electra Desktop.](#i-have-a-javascript-error-right-when-i-start-electra-desktop)
- [I received ECAs on an address I own but it doesn't show up in Electra Desktop.](#i-received-ecas-on-an-address-i-own-but-it-doesnt-show-up-in-electra-desktop)

## I have a JavaScript error right when I start Electra Desktop

If you have this error, please follow the instructions below.

![](https://image.ibb.co/cZnBKH/635a06d7f9fe3cdc4bc44ab3c48efabf_png.jpg)

### Linux

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the File Manager and go to `/home/YOUR_USERNAME/.Electra`.
3. Delete everything **BUT** keep the `peers.dat` and `wallet.dat` files.
4. Start Electra Desktop again.<br>The blockchain will be fully re-downloaded, which may take up to 12h.
5. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

### MacOS

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the Finder and go to `/Users/YOUR_USERNAME/Library/Application Support/Electra` (*⌘⇧G* or _Go > Go to Folder..._)
3. Delete everything **BUT** keep the `peers.dat` and `wallet.dat` files.
4. Start Electra Desktop again.<br>The blockchain will be fully re-downloaded, which may take up to 12h.
5. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

### Windows

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the File Explorer and go to `C:\Users\%USERNAME%\AppData\Roaming\Electra`.
3. Delete everything **BUT** keep the `peers.dat` and `wallet.dat` files.
4. Start Electra Desktop again.<br>The blockchain will be fully re-downloaded, which may take up to 12h.
5. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

## I received ECAs on an address I own but it doesn't show up in Electra Desktop

Depending on what you did, you may have lost them.

However, if you didn't touch you `wallet.dat`, these steps may save your case:

1. Did you try to click on another account and come back to the concerned account ?
2. If yes, did you try to restart Electra Desktop ?
3. If yes, try a soft reset by following the instructions as they are described in [I have a JavaScript error right when I start Electra Desktop](#i-have-a-javascript-error-right-when-i-start-electra-desktop).
4. If you still don't see your transactions after having downloaded the whole blockchain, you can try a hard reset:

> **IMPORTANT**<br>
> **First, be sure that you have your Mnemonic ready.**

### Linux

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the File Manager and go to `/home/YOUR_USERNAME/Electra Desktop`.
3. Delete everything.
4. Start Electra Desktop again.
5. Enter you password as it is asked.
6. Click on _RECOVER A WALLET VIA MNEMONIC_
7. Enter your Mnemonic in the first field. **Don't enter anything in the second field.**
8. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

### MacOS

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the Finder and go to `/Users/YOUR_USERNAME/Library/Application Support/Electra Desktop` (*⌘⇧G* or _Go > Go to Folder..._)
3. Delete everything.
4. Start Electra Desktop again.
5. Enter you password as it is asked.
6. Click on _RECOVER A WALLET VIA MNEMONIC_
7. Enter your Mnemonic in the first field. **Don't enter anything in the second field.**
8. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

### Windows

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the File Explorer and go to `C:\Users\%USERNAME%\AppData\Roaming\Electra Desktop`.
3. Delete everything.
4. Start Electra Desktop again.
5. Enter you password as it is asked.
6. Click on _RECOVER A WALLET VIA MNEMONIC_
7. Enter your Mnemonic in the first field. **Don't enter anything in the second field.**
8. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.
