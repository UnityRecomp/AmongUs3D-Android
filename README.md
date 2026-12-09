# Among Us 3D — Android

![Status](https://img.shields.io/badge/status-experimental%20alpha-orange)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84)
![Architecture](https://img.shields.io/badge/architecture-ARM64-blue)
![Release](https://img.shields.io/badge/release-v0.1.0-blue)

**An unofficial experimental Android port of Among Us 3D, developed using UnityRecomp and SteamRuntime.**

[Downloads / Releases](https://github.com/UnityRecomp/AmongUs3D-Android/releases) · [Report a bug](https://github.com/UnityRecomp/AmongUs3D-Android/issues)

## About the project

This project explores bringing the Windows version of Among Us 3D to Android through static recompilation and platform compatibility work, targeting ARM64 devices.

The project involves translating native game code, adapting Unity IL2CPP runtime integration, graphics and shaders, Android platform services, and Steam compatibility.

It is not an official mobile release, and compatibility is still under development.

## Downloads

**Public release: v0.1.0 Alpha — V22 test build**

| Component | Filename | Size |
| --- | --- | ---: |
| Among Us 3D Android | `AmongUs3D-V22-SteamRuntime-teste3.apk` | 851.85 MiB |
| SteamRuntime | `SteamRuntime-Completo-teste5.apk` | 627.35 MiB |

See the [v0.1.0 release](https://github.com/UnityRecomp/AmongUs3D-Android/releases/tag/v0.1.0) for available files.

## Installation and requirements

- Android device with an ARM64 (arm64-v8a) processor.
- Sufficient free storage for both APKs and their installed data.
- A legitimate Steam account and ownership of Among Us 3D.
- Follow the release-specific instructions for installing and configuring SteamRuntime and the game. The exact setup sequence and supported Android versions may vary between builds.

The project is not intended to bypass Steam ownership checks or provide free access to the original game.

## Development status

| Area | Status |
| --- | --- |
| Native code recompilation | In development; core routines tested |
| Unity IL2CPP integration | In development |
| Android ARM64 runtime | Experimental |
| OpenGL ES rendering and shader conversion | In development |
| SteamRuntime integration | Experimental |
| Device compatibility and performance | Under testing |
| Full gameplay and online stability | Not guaranteed |

This alpha may contain crashes, graphical artifacts, audio issues, input problems or compatibility issues. A successful installation does not guarantee that the game will run on every device.

## Roadmap

- Improve graphics and shader compatibility.
- Improve audio, input and touch controls.
- Improve runtime stability and performance.
- Test more Android devices.
- Document installation, requirements and known issues.
- Improve Steam integration while respecting game ownership requirements.

## Bug reports

Please include the device model, Android version, chipset/GPU, build version, steps to reproduce, and screenshots or relevant logs when possible. Remove account details, authentication tokens and other private information from logs before posting.

## Disclaimer and credits

Among Us 3D and its original game assets, trademarks and code belong to their respective rights holders, including Innersloth and Schell Games where applicable. Unity and Steam are trademarks of their respective owners.

UnityRecomp is an independent fan-developed technical project. It is not affiliated with, endorsed by or sponsored by Innersloth, Schell Games, Unity or Valve.

No license to redistribute the original game or its proprietary components is granted by this repository. Only distribute material for which you have the necessary rights.

---

## Português (Brasil)

O **Among Us 3D Android** é um projeto não oficial de recompilação estática e adaptação da versão de Windows para Android ARM64, utilizando UnityRecomp e SteamRuntime.

A versão pública **v0.1.0 Alpha (build V22)** é experimental. Podem ocorrer travamentos, problemas gráficos, de áudio, controles e incompatibilidade com determinados aparelhos.

Os arquivos disponíveis estão na aba [Releases](https://github.com/UnityRecomp/AmongUs3D-Android/releases). É necessário possuir uma cópia legítima de Among Us 3D na Steam. Consulte as instruções específicas da versão para configurar o SteamRuntime.

Encontrou um problema? Abra uma [issue](https://github.com/UnityRecomp/AmongUs3D-Android/issues) informando o modelo do celular, versão do Android, versão do APK e o erro encontrado.

**Desenvolvido por UnityRecomp.**
