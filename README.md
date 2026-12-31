# The Last Guardian PC — stability fork

Historical fork of [HayatoG/tlg_pc](https://github.com/HayatoG/tlg_pc), with local changes to Vulkan command processing, swapchain/presentation, texture caching and launcher process handling. Not an official port or an actively maintained upstream release. No game files are included.

## Build

On Linux install GCC, CMake, SDL3, Vulkan, FFmpeg, Boost, fmt, Zydis and glslang.

```sh
git submodule update --init --recursive
cd port
TLG_LTO=OFF bash build.sh
cd ..
./tlg_launcher.sh
```

Requires your own game dump. See the [upstream repository](https://github.com/HayatoG/tlg_pc) for details.

## Credits and legal notice

Code base: [gow3_pc](https://github.com/FelipePrado0/gow3_pc) (FelipePrado0), [bloodborne_pc](https://github.com/deadinside28/bloodborne_pc) and [shadPS4](https://github.com/shadps4-emu/shadPS4), all GPL-2.0, as is this project ([LICENSE](port/LICENSE)). ATRAC9 audio via [LibAtrac9](https://github.com/Thealexbarney/LibAtrac9).

This project is not affiliated with Sony Interactive Entertainment, SIE Japan Studio or genDESIGN. The Last Guardian is a trademark of Sony Interactive Entertainment. No game code, files or art are distributed here. The icon is original artwork made for this project.

## Contributing

PRs, fixes and improvements are welcome. Interested in maintaining this project? Open an issue.
