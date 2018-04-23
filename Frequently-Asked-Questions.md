- [I have a "JavaScript error" right when I start the wallet](#i-have-a-javascript-error-right-when-i-start-the-wallet)

## I have a JavaScript error right when I start the wallet

If you have this error, please follow the instructions below.

![](https://image.ibb.co/cZnBKH/635a06d7f9fe3cdc4bc44ab3c48efabf_png.jpg)

### Linux

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the File Manager and go to `/home/YOUR_USERNAME/.Electra`.
3. Delete everything **BUT** keep the `peers.dat` and `wallet.dat` files.
4. Start the Electra Desktop wallet again.<br>The blockchain will be fully re-downloaded, which may take up to 12h.
5. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

### MacOS

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the Finder and go to `/Users/YOUR_USERNAME/Library/Application Support/Electra` (*⌘⇧G* or _Go > Go to Folder..._)
3. Delete everything **BUT** keep the `peers.dat` and `wallet.dat` files.
4. Start the Electra Desktop wallet again.<br>The blockchain will be fully re-downloaded, which may take up to 12h.
5. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.

### Windows

1. Exit any open wallet (_Electra Desktop_ and/or _Electra-qt_).
2. Open the File Explorer and go to `C:\Users\%USERNAME%\AppData\Roaming\Electra`.
3. Delete everything **BUT** keep the `peers.dat` and `wallet.dat` files.
4. Start the Electra Desktop wallet again.<br>The blockchain will be fully re-downloaded, which may take up to 12h.
5. Never use the legacy wallet (_Electra-qt_) again if you crossed this error.