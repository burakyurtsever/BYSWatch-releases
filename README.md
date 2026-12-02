# BYSWatch - Kurulum Dosyalari

BYSWatch; coklu calisma alani, yatay/dikey bolunebilen yerel terminaller, yapay zeka ajan takibi ve
`byswatch` komut satiri araci sunan Windows ve Linux masaustu uygulamasidir.

Bu depo **yalniz derlenmis kurulum dosyalarini** yayinlar. Kaynak kod bu depoda bulunmaz.
Indirmek icin: [Releases](https://github.com/burakyurtsever/BYSWatch-releases/releases/latest)

## Hangi dosya?

| Sistem | Dosya | Not |
|---|---|---|
| Windows 10/11 x64 | `BYSWatch-<surum>-win-x64-setup.exe` | Onerilen. Yonetici izni istemez; kisayol ve `byswatch` CLI'yi kurar. |
| Windows 10/11 x64 | `BYSWatch-<surum>-win-x64-portable.exe` | Kurulumsuz, cift tikla calisir. |
| Debian / Ubuntu amd64 | `byswatch_<surum>_amd64.deb` | `sudo apt install ./byswatch_<surum>_amd64.deb` |
| Linux x86_64 | `BYSWatch-<surum>-linux-x86_64.AppImage` | `chmod +x` sonra calistirin. FUSE2 yoksa `--appimage-extract-and-run` ekleyin. |

Windows paketleri kod imzali degildir; SmartScreen uyarisinda "Ek bilgi" -> "Yine de calistir" secin.

## Butunluk dogrulamasi (SHA-256)

Her release'te `SHA256SUMS.txt` bulunur.

- Linux: `sha256sum -c SHA256SUMS.txt --ignore-missing`
- Windows PowerShell: `Get-FileHash .\BYSWatch-<surum>-win-x64-setup.exe -Algorithm SHA256`

Cikan ozet `SHA256SUMS.txt` icindeki satirla ayni olmalidir.
