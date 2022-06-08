There aren't a lot of resources directed towards documenting various executable file formats.
The ELF file format is not an exception, unfortunately.

--------

An ELF (Executable and Linkable Format) file is composed of multiple sections, each serving a different purpose.

# The File header

The first section (at offset 0) is the file header, which indicates the file encoding, the target architecture, etc.
All the macro names used below (all of which are capitalized identifiers) are defined in the header `elf.h` which is very likely to be shipped with a standard C compiler (such as GCC).
Some identifiers are also used. Every `Elf@@_X` is a specific identifiers taken from the `elf.h` header where `@@` must be replaced with either `32` or `64` depending on whether the file is a 32 bit or 64 bit object.
Links to the relevant `elf.h` parts are put at the start of every field description.

Its layout is as follows (where offsets are computed from the beginning of the section):

| Field name | Size (in bytes) | Offset | Default value? | Description |
|:-------------:|:---------------:|:------:|:-----------:|:--------------|
| `e_ident`     | `EI_NIDENT` | +0 | `ELFMAG0 \| ELFMAG1 \| ELFMAG2 \| ELFMAG3 \| e_class \| e_enc \| e_ver \| e_osabi \| 0...` | Contains the ELF magic number as well as its class (32 or 64 bit), its data encoding (big or little endian), its version and its ABI identification and version. |
| `e_type` | `sizeof Elf@@_Half` | +`EI_NIDENT` | | The object file type, describing whether it is an executable file, a relocatable file (`.a` static library), a shared object file (`.so` dynamic library), etc. All values of the form `ET_*` can be used. |

## The `e_ident` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#_M/EI_NIDENT)

| Field name⁽¹⁾ | Size (in bytes) | Offset | Default value? | Description |
|:-------------:|:---------------:|:------:|:-----------:|:--------------|
| `e_class`     | 1 | +`EI_CLASS` | | The class of the ELF file, which is either `ELFCLASSNONE` (invalid class), `ELFCLASS32` (32 bit object file) or `ELFCLASS64` (64 bit object file). |
| `e_enc` | 1 | +`EI_DATA` | | Describes the data encoding: one of `ELFDATANONE` (invalid), `ELFDATA2LSB` (little endian with 2's complement) or `ELFDATA2MSB` (big endian with 2's complement). |
| `e_ver` | 1 | +`EI_VERSION` | `EV_CURRENT` | The version of the ELF specification used to create this file. Must always be set to `EV_CURRENT`. Any other version number must be considered ill by dynamic interpreters. |
| `e_osabi` | 1 | +`EI_OSABI` | | The C ABI specification version to use to execute this file. Most likely to be `ELFOSABI_NONE` or `ELFOSABI_SYSV` (for System-V, an architecture agnostic specification), but can be any of the `ELFOSABI_*` values. |
| `e_abiver` | 1 | +`EI_ABIVERSION` | | The version of the ABI specification used. |
| `e_pad` | `EI_NIDENT - EI_PAD` | +`EI_PAD` | 0 | Only 0s. |

⁽¹⁾ These names are not part of the official specification.

## The `e_type` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#160)

Below are the valid values as well as their meaning:

| Field name | Description |
|:----------:|:-----------:|
| `ET_NONE` | No file type indicated. The file cannot be executed, although it can still be linked to other files. |
| `ET_REL` | The file is a static library (`.a` file) can be statically relocated by the linker. This means that addresses of unknown functions will be patched by the linker before executing. |
| `ET_EXEC` | The file can be executed by the dynamic interpreter, as long as it is valid and properly formed. |
| `ET_DYN` | A shared object (`.so`) which can be relocated by the dynamic interpreter at runtime. It cannot be executed on its own. |
| `ET_CORE` | The specification defines it as a "core file", although the meaning of this is unknown. |