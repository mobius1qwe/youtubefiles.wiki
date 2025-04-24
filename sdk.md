[Home](../wiki) \> sdk

# Versões da IDE Delphi e compatibilidade com SDK/NDK

| Delphi | minSDK | maxSDK | NDK | NDKPlatform | Androids |
| --- |:---:|:---:| --- |:---:| --- |
| 10.3.3 | 19 | 29[1] | 17.2.4988734 | 17 | 4.4 ~ 10 |
| 10.4.2 | 20 | 31 | 20.1.5948944 | 19 | 6 ~ 12 |
| 11.3 | 20 | 33 | 21.0.6113669 | 19 | 6[2] ~ 13 |
| 12.0 | 24 | 34 | 21.4.7075529 | 23 | 8 ~ 14 |
| 12.1 | 24 | 35 | 21.4.7075529 | 23 | 8 ~ 14 |
| 12.2 | 24 | 35 | 21.4.7075529 | 23 | 8 ~ 14[3] |
| 12.3 | 24 | 36 | 27.1.12297006 | --- | 8 ~ 16 |

* [1] Utilizando a gambiarra do vídeo [Do ZERO ao FUNCIONANDO! Delphi 10.3.3CE com SDK 29](https://www.youtube.com/watch?v=RRMPuZxi0fI)
* [2] Alterando manualmente o NDK Platform para 19 e então, no android.manifest.template.xml definir o minSDKVersion="19"
* [3] Debug não funciona na versão 12.2 em diante