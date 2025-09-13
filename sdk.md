[Home](../wiki) \> sdk

# Versões da IDE Delphi e compatibilidade com SDK/NDK

<details>
<summary>Delphi 10.3.3</summary>

Valores de configuração padrão da IDE
 - minSDK: 19
 - maxSDK: 28 (29[1])
 - NDK: 17.2.4988734
   - NDK Platform: android-22 (17 mínimo suportado)
 - JAVA: 1.8.0_60
 - Versões do Android: 4.4 a 9 (10)

* [1] Utilizando a gambiarra do vídeo [Do ZERO ao FUNCIONANDO! Delphi 10.3.3CE com SDK 29](https://www.youtube.com/watch?v=RRMPuZxi0fI)

</details>
<details>
<summary>Delphi 10.4.2</summary>

Valores de configuração padrão da IDE
 - minSDK: 20
 - maxSDK: 31
 - NDK: 20.1.5948944
   - NDK Platform: android-23 (19 mínimo)
 - JAVA: OpenJDK 8.0.242.08
 - Versões do Android: 6 a 12

* requer pasta `tools\bin` dentro da pasta do SDK para poder permitir a configuração do SDK.
  - se você tiver usando a versão mais recente do Android Studio, pode simplesmente copiar o `avdmanager.bat` do `cmdline-tools\bin` para a pasta `tools\bin` para que o delphi desbloqueie a primeira tela, depois ele consegue achar os arquivos dentro das pastas certas.

</details>
<details>
<summary>Delphi 11.3</summary>

Valores de configuração padrão da IDE
 - minSDK: 20
 - maxSDK: 33
 - NDK: 21.0.6113669
   - NDK Platform: android-23 (19 mínimo)
 - JAVA: 11.0.15.10
 - Versões do Android: 5[2] a 13
 - necessário o gdb modificado da embarcadero disponível [aqui](https://github.com/mobius1qwe/youtubefiles/blob/main/SDK29/gdbserver)

* [2] Alterando manualmente o NDK Platform para 19 e então, no android.manifest.template.xml definir o minSDKVersion="20"

</details>
<details>
<summary>Delphi 12.0</summary>

Valores de configuração padrão da IDE
 - minSDK: 24
 - maxSDK: 34
 - NDK: 21.4.7075529
   - NDK Platform: android-23 (19 mínimo)
 - JAVA: 11.0.15.10
 - Versões do Android: 8 a 14

</details>
<details>
<summary>Delphi 12.1</summary>

Valores de configuração padrão da IDE
 - minSDK: 24
 - maxSDK: 35
 - NDK: 21.4.7075529
   - NDK Platform: android-23 (20 mínimo)
 - JAVA: 11.0.15.10
 - Versões do Android: 8 a 14

</details>
<details>
<summary>Delphi 12.2</summary>

Valores de configuração padrão da IDE
 - minSDK: 24
 - maxSDK: 35
 - NDK: 21.4.7075529
 - JAVA: 21.0.6.7
 - Versões do Android: 8 a 14[3]

* [3] Debug no Android não funciona na versão 12.2 em diante

</details>
<details>
<summary>Delphi 12.3</summary>

Valores de configuração padrão da IDE
 - minSDK: 24
 - maxSDK: 36
 - NDK: 27.1.12297006
 - JAVA: 21.0.6.7
 - Versões do Android: 8 a 16[3]

* [3] Debug no Android não funciona na versão 12.2 em diante

</details>

Link para download do Java(JDK): https://www.openlogic.com/openjdk-downloads