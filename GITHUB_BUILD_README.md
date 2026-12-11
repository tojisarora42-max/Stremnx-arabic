# StremNX GitHub Actions build package

This archive contains the Arabic subtitle font/shaping source experiment plus a GitHub Actions workflow.

## Build on GitHub (no local devkitPro needed)
1. Create a new **public or private** repository in your GitHub account.
2. Upload the contents of the `StremNX-main` folder to the repository root (not the enclosing folder).
3. Open **Actions** and allow workflows if GitHub asks.
4. Select **Build StremNX NRO** and press **Run workflow**. A push to `main` also starts a build.
5. When the run finishes successfully, open the run and download the artifact named `StremNX-Arabic-NRO`. It contains `stremnx.nro`.

## Font
The source expects the font at runtime at `sdmc:/switch/stremnx/fonts/NotoNaskhArabic.ttf`. Create that folder on the Switch SD card and copy your ready TTF there. The font does not need to be committed to GitHub.

## Important
- The workflow compiles the current source tree; it does not prove that Arabic rendering works on-console. Test the NRO on the Switch.
- This path changes subtitle shaping/font selection only. It does not add Arabic to Stremio's subtitle-language discovery list.
- The workflow uses the devkitPro `devkita64` container and installs the Switch portlibs listed in the project README.
