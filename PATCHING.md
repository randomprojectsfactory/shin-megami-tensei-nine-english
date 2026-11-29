# Apply the RC1 English patch

You need your own Japanese Xbox XISO, the RC1 patch, and a 64-bit copy of [xdelta3](https://github.com/jmacd/xdelta/releases). Download **SMT-NINE-English-RC1.xdelta** from the assets on the [RC1 release page](https://github.com/randomprojectsfactory/shin-megami-tensei-nine-english/releases/tag/v1.0.0-rc.1). GitHub’s automatically generated source archives contain the repository documentation.

## 1. Check your files

The patch expects one specific disc layout. A raw full-disc dump, another conversion, or an earlier English build can have the same game title and a different checksum. Compare your files against these SHA-256 values before patching.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Japanese source XISO | 2,188,050,432 | `9f040606b4af02a9d8a32d3d0175da189f3556b0c2541d953a39c69bca8c2521` |
| RC1 patch | 9,208,112 | `fe634b19edfb9bf1a7de6ee343116642cc8412704c8d66ece48f3252ccb6f2c6` |
| English RC1 XISO | 2,204,762,112 | `3629fcb2df57310db3051e43a9e7c254d0849c7ccd532addef4a235f90bb8a56` |

On macOS, use `shasum -a 256 "filename"`. On Linux, use `sha256sum "filename"`. In Windows PowerShell, use `Get-FileHash -Algorithm SHA256 "filename"`.

## 2. Apply to a fresh copy

Place the matching Japanese image and the downloaded patch in the same folder. Run the command from that folder. Substitute your source filename if needed and choose an unused output filename.

```sh
xdelta3 -d -s "Shin Megami Tensei - Nine (Japan).xiso.iso" "SMT-NINE-English-RC1.xdelta" "Shin Megami Tensei - NINE (Japan) T-En.xiso.iso"
```

In PowerShell, use `.\xdelta3.exe` if the executable is in the current folder. A source mismatch or decode error means the output should be discarded. Check the source and patch checksums before retrying.

## 3. Verify and play

Hash the new image and compare it with the **English RC1 XISO** value above. Keep your Japanese image for future releases.

For emulation, select the verified English XISO in the emulator. For an original Xbox hard-drive installation, extract the verified XISO with an Xbox disc-image tool and transfer the complete extracted folder. The executable and script files belong to the same revision. For a disc installation, burn the verified XISO as a disc image and use a console and drive that support your recordable media.
