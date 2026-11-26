# goxsdgo-testdata

A byte-for-byte mirror of the public test inputs of [goxsdgo](https://github.com/polestorm/goxsdgo) that live on
servers some networks cannot reach. goxsdgo's `tools/fetch` downloads every file from its original address first
and falls back to this mirror; either way the file must match the SHA-256 in goxsdgo's `testdata/sources.json`
(also listed in [`SHA256SUMS`](SHA256SUMS)), so the mirror cannot change what is tested.

| Directory | Files | Original source |
|---|---|---|
| `mf-schemas/` | 170 | XML schemas published by the Polish Ministry of Finance and the National Revenue Administration (JPK, KSeF, e-Sprawozdania) and the schemas they import, from `crd.gov.pl`, `jpk.mf.gov.pl`, `gov.pl` and `podatki.gov.pl` |
| `mf-instances/` | 14 | sample JPK files published by the Ministry of Finance on `podatki.gov.pl` (fictitious data) |
| `w3c-schemas/` | 2 | `xml.xsd` and `xlink.xsd` from `www.w3.org` |

The original address of every file is in goxsdgo's `testdata/sources.json`. Files are stored unmodified
(`.gitattributes` turns off line-ending conversion).

Rights: the Ministry of Finance schemas and samples are official documents and materials of public authorities,
which Polish copyright law (art. 4 of the Act of 4 February 1994) excludes from copyright. The W3C schemas are
published by W3C under the W3C Software and Document License; their copyright notices are kept in the files.
This repository adds nothing of its own except this README and `SHA256SUMS`.
