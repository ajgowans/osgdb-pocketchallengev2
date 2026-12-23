# Obscure Systems Games DB for MiSTer - Pocket Challenge V2

**Testing candidate.** Physical gameplay validation is pending.

Educational cartridges in the .pc2 format for the [official WonderSwan core](https://github.com/MiSTer-devel/WonderSwan_MiSTer) and the official Pocket Challenge V2 MGL. The original Pocket Challenge .pcw images remain outside this pack. MAME currently marks the V2 machine unsupported, but MiSTer implements the dedicated cartridge loader. All candidates require practical testing; the Japanese education software includes regional and curriculum variants. The current MAME audit covers 20 distinct dumped cartridge hashes, with 0 exact hashes still missing. Additional variants are deduplicated by full SHA-1. The review catalog records remaining gaps and compatibility flags.

### Installation

```ini
[ajgowans/osgdb-pocketchallengev2]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-pocketchallengev2/db/db.json.zip
```
