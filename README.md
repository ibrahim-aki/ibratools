# IbraTools

IbraTools is a Windows Adobe Premiere Pro CEP panel based on [VibeTools by uncleeai](https://github.com/uncleeai/VibeTools). It saves reusable timeline selections and links external media folders. The original author and third-party components remain credited in [LICENSE](LICENSE) and [CREDITS.md](CREDITS.md).

## Features

- Link folders containing audio, video, images, or MOGRT assets directly from their original paths. Nested folders remain navigable; no bulk media import to the plugin's AppData directory is needed.
- Search asset names across all linked folders and categories, plus individually imported assets.
- Choose **Remove from plugin** to keep a source file, or **Delete source file** to delete the original file.
- Preview assets and place them on the Premiere timeline. Save timeline selections as project fragments.

> This fork has not been verified end-to-end in Premiere Pro. Windows and Premiere Pro 2024 or newer are required by the original extension.

## Install

1. Enable unsigned CEP extensions by setting the string `PlayerDebugMode = 1` under `HKEY_CURRENT_USER\Software\Adobe\CSXS.11` (check the CSXS version of your Premiere installation).
2. Copy this project folder to `C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\VibeTools\`.
3. Copy `support_files\VT_Importer.prm` to `C:\Program Files\Adobe\Common\Plug-ins\7.0\MediaCore\VibeTools\`.
4. Restart Premiere Pro and open **Window > Extensions > IbraTools**.

The extension ID (`com.vibetools.panel`), installation directory, and existing `%APPDATA%\VibeTools` metadata directory retain their original names. This preserves existing folder links and asset records. Linked source media stays at its original path. Saved timeline selections create project fragments and previews; audio processing can create output beside source media.

Before installing from this GitHub repository, download
[`ffmpeg.exe` from the original VibeTools repository](https://github.com/uncleeai/VibeTools/blob/main/vendor/ffmpeg/ffmpeg.exe)
and place it at `vendor/ffmpeg/ffmpeg.exe`. This 83 MB binary could not be
uploaded through the connected GitHub tool. It is required for audio pitch
and reverse processing. It has its own GPLv3 license and corresponding-source
information in [vendor/ffmpeg/LICENSE.txt](vendor/ffmpeg/LICENSE.txt). The native
plugins are included prebuilt; building them requires the Adobe Premiere Pro
C++ SDK, Visual Studio 2022, and the build scripts in `cpp/` and `importer/`.

## License and provenance

The original VibeTools source is MIT licensed, copyright 2026 UncleLuki. The original license text and notices are retained. See [CREDITS.md](CREDITS.md) for bundled component licenses. Adobe and Premiere Pro are trademarks of Adobe Inc.; this is an independent project.