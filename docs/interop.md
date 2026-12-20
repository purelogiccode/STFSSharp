# Interoperability and validation

## Synthetic fixtures

`StfsSharp.Tests/Fixtures/SyntheticStfsPackage.cs` builds deterministic
XBLA/XBLIG packages with:

- a valid XContent header;
- real level-0 (and level-1 for packages over 170 logical blocks) SHA-1 hash
  tables;
- contiguous and non-contiguous block chains;
- read-only and writable-format hash-table layouts, including the secondary
  active index;
- empty files, empty directories, nested directories and FAT timestamps.

The same builder is linked into `StfsSharp.Benchmarks` and `StfsSharp.Fuzz`.
No copyrighted game data is stored in the repository.

## Real-corpus checks

Optional tests validate retail packages when `STFSSHARP_REAL_CORPUS=1` is set.
They extract one archive per family into a temp directory, then exercise the
readers. The 2026-11-07 run used:

| Family | Archive | Result |
|---|---|---|
| XBLA | `Aegis Wing (World) (XBLA).zip` | Open, list, read a file and deep-validate passed. |
| XBLIG | `1on1 Soccer (World) (XBLIG).zip` | Open, list and deep-validate passed. |
| GOD | `Hulu Plus (World) (GOD).zip` | Volume mapping, title metadata, zero prefix, `MICROSOFT*XBOX*MEDIA` at `0x10000`, repeated reads and stream reads passed. |

The test roots are `I:\Xbox 360 XBLA`, `I:\Xbox 360 XBLIG` and
`I:\XBOX 360 Digital` on the development machine. They are not part of the
repository or CI.

A small "Scramble" XBLA archive in the same corpus is a truncated/sparse
package: it declares 5953 logical blocks but stores only 337. `Validate`
correctly reports the mismatch; the real-corpus XBLA test pins a complete
package instead.

## XISOSharp integration

XISOSharp consumes `StfsSharp` 1.0.0 directly as its NuGet dependency and uses
the `StfsSharp` / `StfsSharp.Models` types directly. The historical 1.x
compatibility facades (`XISOSharp.GodHeader`, `XISOSharp.StfsHeader`,
`XISOSharp.StfsPackage`, `XISOSharp.BlockDevice.GodBlockDevice`,
`XISOSharp.Models.God*`/`Stfs*`) were removed in XISOSharp 1.9.0; there are no
facade types or facades scheduled for later removal.

Integration points:

- `StfsFile.IsContainer`, `GodHeader.TryReadVolume`/`ReadTitle`,
  `StfsFile.OpenGodVolume`/`OpenPackage`, `GodVolume` and `StfsPackage` are used
  throughout the library, CLI and GUI.
- `XISOSharp.BlockDevice.GodVolumeBlockDevice` is a public read-only
  `IBlockDevice` adapter over an open `GodVolume` (constructed from a path or
  `GodVolume`, or through `GodVolumeBlockDevice.FromVolume` and
  `XisoImageSource.OpenGodBlockDevice`/`XisoImageSource.OpenBlockDevice`).
  `GodVolume.OpenStream()` remains the seekable `Stream` path.
- `XisoImageSource.OpenRead`/`OpenBlockDevice` expose GOD/SVOD headers and their
  `.data` folders as logical sector streams/devices. `XisoImage`,
  `StfsImage` and `XisoImageFactory` expose the unified `IXisoImage` contract;
  `StfsImage` adapts single-file XBLA/XBLIG packages through `StfsPackage`.
- `title-info`, `stfs-info`, `god-info`, `decompress`, `convert`, checksum and
  `-V`/`Validate` output use `StfsSharp` models directly. `XisoChecksum`
  computes the same sorted-path SHA3-256 tree hash for STFS packages and
  sector/ZAR images.

The StfsSharp contract is an independent MIT-licensed, clean-room, read-only
implementation. Its non-goals are also XISOSharp's:

- no STFS/CON/LIVE/PIRS writing, package rebuild or re-signing;
- saves, profiles and DLC packages are out of scope (XBLA/XBLIG/Community Games
  content types only);
- `Validate` verifies the SHA-1 hash tree, not the RSA signature chain;
- GOD/SVOD exposes the logical disc image; it does not parse FATX inside it;
- truncated marketplace GOD stubs that declare more data than stored
  `DataNNNN` fragments throw `InvalidDataException` with the missing fragment
  and sector instead of being zero-filled.

## Known limitations

- Read-only. There is no STFS writer, rebuild or re-signing support.
- Saves, profiles and DLC packages are out of scope; only XBLA, XBLIG and
  Community Games packages are accepted.
- `Validate` verifies the hash tree, not the RSA signature chain.
- GOD/SVOD reading exposes the logical disc image; it does not parse the FATX
  filesystem inside it.
- The reader does not cache fragment handles across volumes; each `GodVolume`
  owns its open `FileStream` instances.
- Some marketplace GOD stubs declare a logical length far beyond the stored `DataNNNN` bytes (for example, a 38 GB header with a 71 MB fragment). Reads past the stored data throw `InvalidDataException` with the fragment and sector; `decompress` reports the same truncation instead of writing a zero-filled image.
