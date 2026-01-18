# Awesome Game ROM Tools

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome#readme)

## Acknowledgment

All tools in this repository originate from other open-source repositories. We thank the related open-source community and related developers for their generous, long-term, and voluntary contributions!

The tools used in this project are:

+ **3ds**
  + `dihny/3DS-Converters`: [https://github.com/dihny/3DSConverters](https://github.com/dihny/3DSConverters)
  + `xxmichibxx/Batch-CIA-3DS-Decryptor-Redux`: [https://github.com/xxmichibxx/Batch-CIA-3DS-Decryptor-Redux](https://github.com/xxmichibxx/Batch-CIA-3DS-Decryptor-Redux)

+ **Wii U**
  + `VitaSmith/cdecrypt`: [https://github.com/VitaSmith/cdecrypt](https://github.com/VitaSmith/cdecrypt)

(To be continued)

---

## 1. 3DS

### 1.1 Format Introduction

See Also: [https://www.3dbrew.org/wiki/CIA](https://frds.github.io/3DSFileFormats)

#### 1.1.1 CIA

See Also: [https://www.3dbrew.org/wiki/CIA](https://www.3dbrew.org/wiki/CIA)

CIA (CTR Importable Archive) is the installable archive format for Nintendo 3DS:

+ **Usage**: Used to install games, applications, DLC, and system updates on 3DS consoles
+ **Types**: Game CIA (full games), DLC CIA (downloadable content), Update/Patch CIA (game updates), System CIA (system applications), TWL CIA (DSi games for backward compatibility)
+ **Characteristics**: Usually encrypted and needs decryption before use in emulators. Can be installed directly on modified 3DS consoles using tools like FBI.

#### 1.1.2 CCI

CCI (CTR Cart Image), also known as NCSD format, is the cartridge dump format:

+ **Usage**: Complete image of physical 3DS game cartridges
+ **Characteristics**: Contains NCSD (CTR Card Image) container. Can be decrypted and run directly in emulators like Citra. Can be trimmed to remove unused data and reduce file size.
+ **Difference from CIA**: CCI is a cartridge image, while CIA is an installable package format.

#### 1.1.3 3DS

The `.3ds` file extension was previously used to denote 3DS game ROMs. In modern usage:

+ `.cci` extension is preferred for cartridge images (NCSD format)
+ `.cia` extension is used for installable packages
+ `.3ds` and `.cci` may be used interchangeably in some cases, both referring to cartridge image format
+ Some tools and emulators may still use `.3ds` extension, but it essentially refers to CCI/NCSD format.

---

### 1.2 ROM tools

#### 1.2.1 3DS-Converters

3DS-Converters includes a set of tools for converting 3DS ROM formats. It can conveniently perform conversions as needed. However, please note one thing: *CIA files are sometimes encrypted*, and encrypted CIAs cannot be directly converted to 3DS/CCI; before doing so, remember to decrypt them first.

<img src="./images/1.2.1.png" alt="3DS-Converters" width="50%">

#### 1.2.2 Batch CIA 3DS Decryptor Redux

Batch CIA 3DS Decryptor Redux is a very classic tool that can directly convert a large number of encrypted CIA files into unencrypted CCI files in one go (i.e., decryption + format conversion). In some situations, it is very useful.

However, if it’s a batch of unencrypted CIA files, please consider `3DS-Converters` first.

<img src="./images/1.2.2.png" alt="Batch CIA 3DS Decryptor Redux" width="50%">

---

## 2. Wii U

### 2.1 Format Introduction

#### 2.1.1 WUD/WUX

WUD (Wii U Disc) and WUX (Wii U Disc Compressed) are disc image formats for Wii U games:

+ **WUD**: Raw disc dump of Wii U game discs, containing the complete disc image including all partitions and data. Typically very large (up to 23GB for dual-layer discs).
+ **WUX**: Compressed version of WUD files, using lossless compression to reduce file size significantly (often 40-60% smaller). Can be decompressed back to WUD format.
+ **Usage**: Both formats can be used in Cemu emulator. WUX is preferred for storage due to smaller size, while WUD provides faster loading.
+ **Characteristics**: Contains encrypted content that needs to be decrypted for modification or extraction.

#### 2.1.2 NUS

NUS (Nintendo Update Server) format refers to the directory structure used by Nintendo's CDN:

+ **Structure**: Contains encrypted content files (.app), metadata files (.h3), and a title metadata file (tmd)
+ **Usage**: Downloaded from Nintendo's servers for system updates, games, and DLC. Can be installed on Wii U consoles or used with emulators.
+ **Characteristics**: Files are encrypted and require decryption using tools like cdecrypt before they can be used or modified.
+ **Common files**: title.tmd (title metadata), title.tik (ticket/encryption key), .app files (encrypted content), .h3 files (hashes)

#### 2.1.3 WUP

WUP (Wii U Package) is the installable package format for Wii U:

+ **Usage**: Official format for Wii U game installations, containing all necessary files to install a game on the console
+ **Structure**: Similar to NUS format but organized as a complete package ready for installation
+ **Types**: Can contain full games, updates, or DLC
+ **Characteristics**: Typically encrypted and needs proper installation through Wii U's installation system or custom firmware tools like WUP Installer

#### 2.1.4 Unpacked/Folder format

Unpacked/Folder format is the decrypted directory structure of Wii U games:

+ **Structure**: Contains three main directories:
  + `content/`: Game data files, assets, and resources
  + `code/`: Executable files (.rpx for main executable, .rpl for libraries)
  + `meta/`: Game metadata including title information, icon, and bootTvTex.tga
+ **Usage**: Result of decrypting NUS content or extracting WUD/WUX images. Can be loaded directly by Cemu emulator.
+ **Advantages**: Easy to modify and explore game files, no need for decryption during loading, faster access to individual files
+ **Characteristics**: Unencrypted format, requires more disk space than compressed formats, most accessible format for modding

#### 2.1.5 WUA

WUA (Wii U Archive) is a modern compressed archive format for Wii U games:

+ **Purpose**: Designed as a more efficient alternative to WUD/WUX, combining better compression with faster loading
+ **Usage**: Supported by modern versions of Cemu emulator (1.27.0+)
+ **Advantages**: Better compression ratios than WUX, faster decompression during gameplay, single-file format for easy management
+ **Characteristics**: Proprietary format specifically designed for Cemu emulator, not used on actual Wii U consoles

---

### 2.2 ROM tools

#### 2.2.1 cdecrypt

The cdecrypt tool can convert encrypted NUS format into Unpacked Format (i.e., the `content/`, `code/`, and `meta/` folders).

> Note that on Windows, It is feasible to drag and drop a directory/file directly onto `cdecrypt.exe`.

### 2.2.2 cemu

Yes, CEMU itself can be used to convert ROM formats; the WUA format was initiated by CEMU.

In Cemu's Title Manager, it's easy to convert ROM into WUA format.

<img src="images/2.2.2.jpg" alt="Cemu Convert to WUA" width="70%">
