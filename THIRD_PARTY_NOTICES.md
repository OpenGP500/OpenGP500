# Third-party notices

The OpenGP500 build contains code and assets from the following third-party works. **The full license
texts travel with every build in `THIRD_PARTY_NOTICES.txt`** (next to the program); this page is a summary.

| Work | Author | Used for | License |
|---|---|---|---|
| pl_mpeg | Dominic Szablewski (https://phoboslab.org) | Playing the intro films from your copy: managed C# port of its MPEG-1 video decoder, MPEG-1 Layer II audio decoder and demultiplexer | MIT |
| kjmp2 | Martin J. Fiedler | MPEG audio decoding, through pl_mpeg. Altered source version (ported); not the original | zlib-style |
| SharpCompress 0.50.12 | Adam Hathcock | Reading `.rar`, `.7z` and `.zip` mods | MIT |
| acefile | Daniel Roethlisberger | Reading `.ace` mods: managed C# adaptation of its reading and decompression code (ACE format and algorithms by Marcel Lemke) | BSD-2-Clause |
| ZstdSharp (inside SharpCompress; not used by the game) | Oleg Stepanischev | Managed port of zstd shipped in the SharpCompress DLL | MIT |
| zstd (origin of ZstdSharp) | Meta Platforms, Inc. and affiliates | Same, inherited through ZstdSharp | BSD 3-Clause |
| XZ.NET (inside SharpCompress; not used by the game) | @sambott | XZ implementation on which the SharpCompress xz reader is based, shipped in the DLL | MIT |
| XZ BCJ filters (inside SharpCompress; not used by the game) | Louis-Michel Bergeron, on behalf of aDolus Technology Inc. | xz BCJ filters support in the SharpCompress DLL (credit only; no separate license, travels under SharpCompress's MIT) | MIT (SharpCompress) |
| managed-lzma (inside SharpCompress) | Tobias Käs | 7Zip implementation on which the SharpCompress 7z reader is based, shipped in the DLL | MIT |
| Bouncy Castle (inside SharpCompress) | The Legion Of The Bouncy Castle | License block credited in the SharpCompress README, shipped with the DLL | MIT |
| System.Runtime.CompilerServices.Unsafe | .NET Foundation and Contributors | Used by SharpCompress | MIT |
| Liberation Sans | Red Hat, Inc., Google Corporation and contributors | Default text font (unmodified) | SIL Open Font License 1.1 |

The Unity engine and its packages are used under their own terms and are not repeated here.
