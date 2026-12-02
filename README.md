# tt-hart-fw

## Overview
tt-hart-fw is low level firmware for Tenstorrent RISC-V cores (harts).
It currently provides one component, the instruction patch (ipatch).

The instruction patch holds:

* instruction patch code, run by the harts themselves, that works around
  CPU errata
* register settings for required initialisation and chicken bits

tt-hart-fw is not a standalone firmware. It has no ECC, signing or
encryption of its own and is intended to be linked into a firmware image
or container that provides those. An external agent (the CPL, a script,
an emulator, etc) loads it and programs the patch and other registers it
describes.

### Hardware Support

tt-hart-fw currently targets the Ascalon core as used in the Atlantis
SoC. The intention is that all cores and workarounds build from the same
source, with configuration options selecting the result.

## Using

tt-hart-fw is in early development. Build instructions and a description
of the image format will be added here as the code lands.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for information on how to contribute to this project.

## License

This project is licensed under the terms described in:

* [LICENSE](LICENSE) – code license
* [LICENSE_understanding.txt](LICENSE_understanding.txt) – license summary and clarification
