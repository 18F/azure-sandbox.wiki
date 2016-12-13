# Fortify Static Code Analyzer (SCA) Manual Install

Fortify SCA installs easily with the provided installer.  There are no dependencies.

## Steps

1. Locate and SCA Install media and unzip
2. Run the Installer, `HP_Fortify_SCA_and_Apps_4.40_windows_x64` for me
3. Use all installer defaults.

Launch Powershell.  You should be able to call `sourceanalyzer -h`.

## License

The `fortify.license` provided from TSA was not correct. We had the same issue for Fortify SSC.  The license file should start with something like `#Created 2016-12-01
Metadata:`