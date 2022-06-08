There aren't a lot of resources directed towards documenting various executable file formats.
The ELF file format is not an exception, unfortunately.

An ELF (Executable and Linkable Format) file is composed of multiple sections, each serving a different purpose.

-----------------

# The File Header

The first section (at offset 0) is the file header, which indicates the file encoding, the target architecture, etc.
All the macro names used below (all of which are capitalized identifiers) are defined in the header `elf.h` which is very likely to be shipped with a standard C compiler (such as GCC).
Some identifiers are also used. Every `Elf@@_X` is a specific identifiers taken from the `elf.h` header where `@@` must be replaced with either `32` or `64` depending on whether the file is a 32 bit or 64 bit object.
Links to the relevant `elf.h` parts are put at the start of every field description.

Its layout is as follows:

| Field name | Size (in bytes) | Default value? | Description |
|:-------------:|:---------------:|:-----------:|:--------------|
| `e_ident`     | `EI_NIDENT` | `ELFMAG0 \| ELFMAG1 \| ELFMAG2 \| ELFMAG3 \| ei_class \| ei_enc \| ei_ver \| ei_osabi \| ei_abiver \| ei_pad` | Contains the ELF magic number as well as its class (32 or 64 bit), its data encoding (big or little endian), its version and its ABI identification and version. |
| `e_type` | `sizeof Elf@@_Half` | | The object file type, describing whether it is an executable file, a relocatable file (`.a` static library), a shared object file (`.so` dynamic library), etc. All values of the form `ET_*` can be used. |
| `e_machine` | `sizeof Elf@@_Half` | | The machine this file is meant to be executed on. If `EM_NONE`, the file will not be executed anywhere. |
| `e_version` | `sizeof Elf@@_Word` | | The version of the ELF specification used for this file. Must be `EV_CURRENT`. |
| `e_entry` | `sizeof Elf@@_Addr` | | The virtual address of the entry point, if the file is executable else `0`. |
| `e_phoff` | `sizeof Elf@@_Off` | | The file offset (in bytes, from the beginning of the file) of the "Program Header" in the file. 0 if there are none. |
| `e_shoff` | `sizeof Elf@@_Off` | | The file offset (in bytes, from the beginning of the file) of the "Section Header". 0 if there are none. |
| `e_flags` | `sizeof Elf@@_word` | `0x0` | Some processor-specific flags, but most likely to be 0. |
| `e_ehsize` | `sizeof Elf@@_Half` | `sizeof Elf@@_Ehdr` | The size (in bytes) of this header. This must be equal to `sizeof Elf@@_Ehdr`. |
| `e_phentsize` | `sizeof Elf@@_Half` | `sizeof Elf@@_Phdr` | The size (in bytes) of every entry in the "Program Header Table". |
| `e_phnum` | `sizeof Elf@@_Half` | | Corresponds to the number of entries inside the "Program Header Table". Must be 0 if the table is empty. |
| `e_shentsize` | `sizeof Elf@@_Half` | `sizeof Elf@@_Shdr` | The size of an entry inside the "Section Header Table". Must be equal to `Elf@@_Shdr`. |
| `e_shnum` | `sizeof Elf@@_Half` | | The number of entries in the "Section Header Table". 0 if the table is empty. |
| `e_shstrndx` | `sizeof Elf@@_Half` | | The offset (in bytes, from the beginning of the file) of the `.shstrndx` file section, containing the names of every section in this file. |

### The `e_ident` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#_M/EI_NIDENT)

| Field name⁽¹⁾ | Size (in bytes) | Default value? | Description |
|:-------------:|:---------------:|:-----------:|:--------------|
| `ei_class`     | 1 | | The class of the ELF file, which is either `ELFCLASSNONE` (invalid class), `ELFCLASS32` (32 bit object file) or `ELFCLASS64` (64 bit object file). |
| `ei_enc` | 1 | | Describes the data encoding: one of `ELFDATANONE` (invalid), `ELFDATA2LSB` (little endian with 2's complement) or `ELFDATA2MSB` (big endian with 2's complement). |
| `ei_ver` | 1 | | `EV_CURRENT` | The version of the ELF specification used to create this file. Must always be set to `EV_CURRENT`. Any other version number must be considered ill by dynamic interpreters. |
| `ei_osabi` | 1 | | The C ABI specification version to use to execute this file. Most likely to be `ELFOSABI_NONE` or `ELFOSABI_SYSV` (for System-V, an architecture agnostic specification), but can be any of the `ELFOSABI_*` values. |
| `ei_abiver` | 1 | | The version of the ABI specification used. |
| `ei_pad` | `EI_NIDENT - EI_PAD` | 0 | Only 0s. |

⁽¹⁾ These names are not part of the official specification.

### The `e_type` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#160)

Below are the valid values as well as their meaning:

| Field name | Description |
|:----------:|:-----------:|
| `ET_NONE` | No file type indicated. The file cannot be executed, although it can still be linked to other files. |
| `ET_REL` | The file is a static library (`.a` file) can be statically relocated by the linker. This means that addresses of unknown functions will be patched by the linker before executing. |
| `ET_EXEC` | The file can be executed by the dynamic interpreter, as long as it is valid and properly formed. |
| `ET_DYN` | A shared object (`.so`) which can be relocated by the dynamic interpreter at runtime. It cannot be executed on its own. |
| `ET_CORE` | The specification defines it as a "core file", although the meaning of this is unknown. |

### The `e_machine` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#173)

-----------------

# The Section Header

The Section Header describes a single section inside the file. (see https://code.woboq.org/userspace/glibc/elf/elf.h.html#383)
This is its layout:

| Field name | Size (in bytes) | Default value? | Description |
|:----------:|:---------------:|:--------------:|:------------|
| `sh_name` | `sizeof Elf@@_Word` | | The offset (in bytes) from the beginning of the "Section String Table". This must point to a NUL-terminated string. |
| `sh_type` | `sizeof Elf@@_Word` | | The type of the section described. |
| `sh_flags` | `sizeof Elf64_Xword` or `sizeof Elf32_Word` | `0x0` | Some flags. |
| `sh_addr` | `sizeof Elf@@_Addr` | | The virtual address of the section at runtime. |
| `sh_offset` | `sizeof Elf@@_Off` | | The file offset (in bytes) to the section described by this header. | `sh_size` | `sizeof Elf64_Xword` or `sizeof Elf32_Word` | | The size of the section described, in bytes. |
| `sh_link` | `sizeof Elf@@_Word` | | TODO |
| `sh_info` | `sizeof Elf@@_Word` | | TODO |
| `sh_addralign` | `sizeof Elf64_Xword` or `sizeof Elf32_Word` | | The alignment of the section described. |
| `sh_entsize` | `sizeof Elf64_Xword` or `sizeof Elf32_Word` | | The size of every entry if the section described is a table, else 0. |

### The `sh_type` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#430)

Describes the kind of section this header points to.
Must be one of:

| Macro name | Description |
|:----------:|:------------|
| `SHT_NULL` | This is the type of an unused section header table entry. |
| `SHT_PROGBITS` | The section contains machine code (also known as "program data") to be executed. |
| `SHT_SYMTAB` | The section is a symbol table. |
| `SHT_STRTAB` | The section is a string table, containing NUL-terminated strings all concatenated next to each other. |
| `SHT_RELA` | The section is a relocation table with addends. |
| `SHT_REL` | the section is a relocation table but without addends. |
| `SHT_HASH` | The section is a symbol hash table. |
| `SHT_DYNAMIC` | The section contains dynamic linking information. |
| `SHT_NOBITS` | An empty section for program space with no data (bss). This is statically allocated at runtime. |
| `SHT_DYNSYM` | The section is a dynamic linker symbol table. |

### The `sh_flags` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#469)

This field describes some flags which apply to the section described:

| Flag name | Description |
|:---------:|:------------|
| `SHF_WRITE` | The section can be written to at runtime. |
| `SHF_ALLOC` | The section needs to be allocated during execution. This is needed, for example, if the section is writable. |
| `SHF_EXECINSTR` | The section contains executable bits. |
| `SHF_STRINGS` | The section contains NUL-terminated strings. |

## Table entries for a symbol table

A symbol table (described by a `SHT_SYMTAB` section) contains multiple entries, each described a single symbol.
This table must start with an empty entry `{ .st_name = 0, .st_value = 0x0, .st_size = 0x0, .st_info = ELF@@_ST_INFO(STB_LOCAL, STT_NOTYPE), .st_other = STV_DEFAULT, .st_shndx = STN_UNDEF }`.
The section header referencing this table must have its field `sh_entsize` set to `sizeof Elf@@_Sym`.

### Structure of a symbol table entry
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#517)

This is one of the structures which changes depending on 32 or 64 bit object file.
- For 32 bit, this is:

| Field name | Size | Description |
|:----------:|:----:|:------------|
| `st_name` | `sizeof Elf32_Word` | The index (in bytes) of the symbol name in the string table. |
| `st_value` | `sizeof Elf32_Addr` | The offset (in bytes) of the value, from the beginning of the referenced section. |
| `st_size` | `sizeof Elf32_Word` | The size (in bytes) of the value. |
| `st_info` | `sizeof unsigned char` | The type of a symbol alongside its binding. |
| `st_other` | `sizeof unsigned char` | The visibility of a symbol. This needs to be encoded using the `ELF32_ST_VISIBILITY(o)` macro. |
| `st_shndx` | `sizeof Elf32_Section` | The section index to reference which section this symbol is found inside. `STN_UNDEF` if no section references this symbol. |

- For 64 bit, this is:

| Field name | Size | Description |
|:----------:|:----:|:------------|
| `st_name` | `sizeof Elf64_Word` | The index (in bytes) of the symbol name in the string table. |
| `st_info` | `sizeof unsigned char` | The type of a symbol alongside its binding. |
| `st_other` | `sizeof unsigned char` | The visibility of a symbol. This needs to be encoded using the `ELF64_ST_VISIBILITY(o)` macro. |
| `st_shndx` | `sizeof Elf64_Section` | The section index to reference which section this symbol is found inside. `STN_UNDEF` if no section references this symbol. |
| `st_value` | `sizeof Elf64_Addr` | The offset (in bytes) of the value, from the beginning of the referenced section. |
| `st_size` | `sizeof Elf64_XWord` | The size (in bytes) of the value. |

### The `st_info` field

This field describes the type and binding of a symbol.
This is constructed using the `ELF@@_ST_INFO(binding, type)` macro which takes as parameter the following entries:

- binding: (see https://code.woboq.org/userspace/glibc/elf/elf.h.html#582)

| Macro name | Description | 
|:----------:|:------------|
| `STB_LOCAL` | A local symbol, which can only be referenced from inside this object file. |
| `STB_GLOBAL` | A global symbol, referenceable from other object files. |
| `STB_WEAK` | TODO |

- type: (see https://code.woboq.org/userspace/glibc/elf/elf.h.html#594)

| Macro name | Description |
|:----------:|:------------|
| `STT_NOTYPE` | No type specified. |
| `STT_OBJECT` | This symbol describes a data object, mainly found in `.data` sections. |
| `STT_FUNC` | Thie symbol is a code object, found in `.text` alike sections. |
| `STT_SECTION` | The symbol relates to a section. |
| `STT_FILE` | TODO |
| `STT_COMMON` | TODO |
| `STT_TLS` | The symbol is a thread-local data object. |

### The `st_other` field
(see https://code.woboq.org/userspace/glibc/elf/elf.h.html#618)

This field describes the visibility of the symbol.
The meaning of "visibility" is actually not really understood at this point.

## Relocation tables entries

The relocation table is used as a patching mecanism for symbols whose addresses are not yet known, but will be eventually.
Its name (either `.rel.X` or `.rela.X`) contains the name of the section (`X`) to which relocation will be applied to (e.g. the table `.rela.text` relocates symbols found in the `.text` section).
This is the linker's job to exploit this table to patch the executable code with the correct resolved addresses.

Relocation entries come in two flavors:
- Absolute symbol addresses (also known as "without addend").

  The structure of such entry is as follows:

| Field name | Size | Description |
|:----------:|:----:|:------------|
| `r_offset` | `sizeof Elf@@_Addr` | This is the offset at which to patch the ELF file, from the beginning of the parent section. |
| `r_info` | `sizeof Elf64_Xword` or `sizeof Elf32_Word` | Holds various information about the relocation entry, such as the type of relocation and the index of the symbol to be relocated. |

- Relative symbol addresses ("with addend").

  The structure is organised as follows:

| Field name | Size | Description |
|:----------:|:----:|:------------|
| `r_offset` | `sizeof Elf@@_Addr` | This is the offset at which to patch the ELF file, from the beginning of the parent section. |
| `r_info` | `sizeof Elf64_Xword` or `sizeof Elf32_Word` | Holds various information about the relocation entry, such as the type of relocation and the index of the symbol to be relocated. |
| `r_addend` | `sizeof Elf64_Sxword` or `sizeof Elf32_Sword` | The relative offset from the referenced symbol which points to the symbol to relocate. |

### The `r_info` field

This field holds information about a relocation type, and the relative symbol which forms the basis of this relocation.
This is generated using the `ELF@@_R_INFO` macro. Each individual part can be retrieved by calling the macros `ELF@@_R_SYM` and `ELF@@_R_TYPE`.

The type of the relocation is specified using the `R_*` macros. (see https://code.woboq.org/userspace/glibc/elf/elf.h.html#2723)

The symbol part of this field is the index of the symbol (minus 1) inside the `.symtab` section and corresponds to the symbol used as the basis for determining the address used for patching.

### The `r_addend` field

This field is used to add an offset to the base symbol's address.
This makes it possible to reference an address from the beginning of a section (e.g. `.data + 4`) or other symbols.

# The Program Header

These headers are only really useful when building an executable ELF file or a shared object.
The structure depends on the ELF file class (32 or 64 bit):

- for 32 bit files:

| Field name | Size | Description |
|:----------:|:----:|:------------|
| `p_type` | `sizeof Elf32_Word` | 

- for 64 bit files:

