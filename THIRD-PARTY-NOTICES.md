# Elk_Draw — third-party notices

Elk_Draw is written from scratch. The components below are not written by its author; they are
included in the program as published by their authors, under the licences named here. This file and
the `licenses` folder next to it are shipped with every build of Elk_Draw.

Checked against the package list (`dotnet list ChemEditor.sln package --include-transitive`) and the
licence files in the NuGet packages on 15 October 2026. When a package is added or updated, check
this file again (see the end).

---

## Components and licences

| Component | Version | Used for | Licence | Copyright | Full text |
|---|---|---|---|---|---|
| .NET runtime and libraries | 10.0 | the program's runtime (inside the self-contained, Mac and Native AOT builds) | MIT | © .NET Foundation and Contributors | `licenses/DotNet-LICENSE.txt`; parts by others: `licenses/DotNet-THIRD-PARTY-NOTICES.txt` |
| Avalonia, Avalonia.Desktop, Avalonia.Themes.Fluent, Avalonia.Skia, Avalonia.Win32, Avalonia.Native, Avalonia.X11, Avalonia.FreeDesktop, Avalonia.Remote.Protocol | 11.3.22 | user interface | MIT | Copyright 2013-2026 © The AvaloniaUI Project | MIT text below |
| Avalonia.Fonts.Inter | 11.3.22 | package that carries the Inter typeface | MIT | Copyright 2013-2026 © The AvaloniaUI Project | MIT text below |
| Inter typeface (inside Avalonia.Fonts.Inter) | 3.019 | user-interface font | SIL Open Font License 1.1 | Copyright 2020 The Inter Project Authors (https://github.com/rsms/inter). "Inter" is a trademark of rsms. | `licenses/Inter-OFL.txt` |
| Avalonia.Angle.Windows.Natives (ANGLE, `av_libglesv2.dll`) | 2.1.25547.20250602 | Avalonia's OpenGL layer on Windows | BSD 3-Clause | Copyright 2018 The ANGLE Project Authors; package © 2013-2025 The AvaloniaUI Project | `licenses/ANGLE-LICENSE.txt` |
| SkiaSharp (+ SkiaSharp.NativeAssets.*) | 2.88.9 | 2D drawing | MIT | Copyright (c) 2015-2016 Xamarin, Inc.; Copyright (c) 2017-2018 Microsoft Corporation | MIT text below |
| HarfBuzzSharp (+ HarfBuzzSharp.NativeAssets.*) | 8.3.1.1 | text shaping | MIT | Copyright (c) 2015-2016 Xamarin, Inc.; Copyright (c) 2017-2018 Microsoft Corporation | MIT text below |
| Native libraries inside SkiaSharp and HarfBuzzSharp: Skia, HarfBuzz, ANGLE, FreeType, libpng, zlib, expat, libjpeg-turbo, libwebp, ICU, sfntly, piex, DNG SDK and others | as shipped in the packages above | drawing, fonts and images | various (BSD, MIT, "Old MIT", FreeType, zlib, libpng, ICU, Apache-2.0, …) | their authors, as listed in the file | `licenses/SkiaSharp-HarfBuzzSharp-NOTICES.txt` (Microsoft's own notice file from the packages, unchanged) |
| MicroCom.Runtime | 0.11.0 | Avalonia's native interop | MIT | Copyright 2021 © Nikita Tsukanov | MIT text below |
| Tmds.DBus.Protocol | 0.21.3 | Avalonia on Linux only | MIT | Copyright Tom Deseyn | MIT text below |
| InChIKey hashing procedure (ported into InchiKey.cs) | — | computing InChIKeys | MIT | © IUPAC and InChI Trust | MIT text below |
| InChI library (`libinchi.dll`), built unchanged from the IUPAC source as described in `native/inchi` | 1.07.5 | InChI and InChIKey (Edit › Copy As, Insert Structure from InChI, command line), all editions | MIT | Copyright (c) 2024 InChI Project; © IUPAC and InChI Trust | `licenses/InChI-LICENSE.txt` |
| RDKit C library (`rdkitcffi.dll`), with the descriptor extension in `native/rdkit` | 2026.03.1 | Analyze › Descriptors, QSAR Data Set and QSAR Model (every edition) | BSD 3-Clause | Copyright (c) 2006-2015, Rational Discovery LLC, Greg Landrum, and Julie Penzotti and others | `licenses/RDKit-LICENSE.txt` |
| RingDecomposerLib (inside `rdkitcffi.dll`) | 1.1.3 | ring perception for RDKit | BSD 3-Clause | Copyright (c) 2016 University of Hamburg, ZBH - Center for Bioinformatics; Niek Andresen, Florian Flachsenberg, Matthias Rarey | `licenses/RingDecomposerLib-LICENSE.txt` |
| ONNX Runtime (Microsoft.ML.OnnxRuntime, `onnxruntime.dll`, `libonnxruntime.so`/`.dylib`) | 1.20.1 | Structure › Insert Structure from Image, DECIMER's models run inside Elk_Draw when they are installed; its Windows trace events are switched off | MIT | Copyright (c) Microsoft Corporation | MIT text below; parts by others: `licenses/OnnxRuntime-THIRD-PARTY-NOTICES.txt` |
| Boost (inside `rdkitcffi.dll`, linked statically) | 1.91 | used by RDKit | Boost Software License 1.0 | the Boost authors | `licenses/Boost-LICENSE_1_0.txt` |
| Eigen (inside `rdkitcffi.dll`, header-only) | 3 | linear algebra in RDKit | MPL-2.0 | the Eigen authors; unmodified source at https://gitlab.com/libeigen/eigen | `licenses/Eigen-MPL-2.0.txt` |

### Data

| Data | Used for | Licence | Source |
|---|---|---|---|
| NMRexp (Wang, Zhu; *Scientific Data* 2025; Zenodo doi:10.5281/zenodo.17296666), file `NMRexp_10to24_1_1004.parquet` | the ¹³C, ¹H, ¹⁹F and ³¹P rule values of the built-in increment NMR prediction (`src/Chem.IO/IncrementNmrFitted.cs`) and the solvent changes (`src/Chem.IO/NmrSolvents.cs`) | Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/) | https://zenodo.org/records/17296666 |
| Bond radii (rB0) of RDKit's periodic-table data (`Code/GraphMol/atomic_data.cpp`) | Labute surface area and the Hall–Kier α of Elk_Draw's own descriptor engine (`src/Chem.Descriptors/ElkDescriptorEngine.cs`), the fallback when `rdkitcffi.dll` is missing; the engine follows RDKit's published descriptor definitions but contains no RDKit code | BSD 3-Clause, Copyright (c) 2006-2015, Rational Discovery LLC, Greg Landrum, and Julie Penzotti and others (`licenses/RDKit-LICENSE.txt`) | RDKit 2026.03.1 |

Changes: no part of NMRexp is shipped. Its ¹³C and ¹H peak lists were used to refit about 950 increment
values, its ¹⁹F and ³¹P peak lists about 360 more (2026-10-25), (least squares, peaks matched to atoms in sorted order) and about 100 solvent changes (medians
over compounds measured in both CDCl₃ and the solvent); only those numbers are in
Elk_Draw. NMRexp's authors do not endorse Elk_Draw.

The measured ¹H and ¹³C shifts of 58 common solvents, reagents, greases and gases in 12 deuterated solvents in
`src/Chem.IO/NmrImpurities.Data.cs` are taken from G. R. Fulmer, A. J. M. Miller, N. H. Sherden, H. E. Gottlieb,
A. Nudelman, B. M. Stoltz, J. E. Bercaw, K. I. Goldberg, *Organometallics* 2010, 29, 2176–2179
(doi:10.1021/om100106e), Supporting Information, Tables S1 and S2 (`tools/fulmer`). Only the measured values are
used; Elk_Draw Pro gives them for those compounds, marks them as impurities in predicted spectra, and uses them for
some of the solvent changes. The authors and the American Chemical Society do not endorse Elk_Draw.

The coordination geometry of metal complexes (`src/Chem.Core/Coordination.cs`, `src/Chem.Core/ComplexIsomers.cs`)
follows the published rules of MeCoBi (Frei lab, https://github.com/TheFreiLab/MeCoBi, MIT licence): the choice of
polyhedron from the coordination number, d-electron count and chelates, η ligands as one site at their centre, isomers
as assignments of sites to the polyhedron's corners, the 18-electron check and the checks after a calculation. Elk_Draw
is written independently in C# and contains no MeCoBi code and none of its data (in particular not its metal–ligand
distance table, which is derived from the Cambridge Structural Database); metal–ligand bond lengths come from the
covalent radii of Cordero et al. (*Dalton Trans.* 2008, 2832). MeCoBi's authors do not endorse Elk_Draw.

### Not shipped (used only to build or test)

- Avalonia.BuildServices 11.3.2 (MIT, © The AvaloniaUI Project) — build-time only.
- Test packages: xunit 2.9.2 with xunit.core, xunit.assert, xunit.extensibility.core,
  xunit.extensibility.execution 2.9.2, xunit.abstractions 2.0.3, xunit.analyzers 1.16.0,
  xunit.runner.visualstudio 2.8.2 (Apache-2.0); Microsoft.NET.Test.Sdk, Microsoft.CodeCoverage,
  Microsoft.TestPlatform.ObjectModel, Microsoft.TestPlatform.TestHost 17.11.1 (MIT);
  Newtonsoft.Json 13.0.1 (MIT).
- Python RDKit (BSD 3-Clause) — continuous-integration checks, and the reference values for the descriptor tests (`native/rdkit/make_ref.py`).
- The HarfBuzzSharp/SkiaSharp WebAssembly assets are in the package list but not used by any
  Elk_Draw build.

### External programs (not included)

Elk_Draw can start these if the user has installed them, but does **not** include them: MOPAC
(Apache-2.0), xtb (LGPL-3.0), Python and its packages, and — for Structure › Insert Structure from
Name — OPSIN (MIT, University of Cambridge; `opsin-cli-*-jar-with-dependencies.jar` in an `opsin`
folder next to the program, or `tools/opsin` in the source tree) with a Java runtime; for Structure ›
Name Structure, Copy As › Name and `elkdraw name` — Orthonym (MIT; K. Rajan, A. Zielesny, C. Steinbeck,
"Orthonym: verified IUPAC names for chemical structures in the wild", ChemRxiv 2026,
doi:10.26434/chemrxiv.15009769; software doi:10.5281/zenodo.23044199), a Python package installed with pip
that brings RDKit and uses OPSIN and centres (Java), or the Orthonym pack made from it (`tools/orthonym/make_pack.py`),
which can be handed out with Elk_Draw: Orthonym and its packages (RDKit, numpy, lxml: BSD; JPype: Apache-2.0;
Pillow: MIT-CMU) with python.org's embeddable Python (PSF), a Java runtime cut from Eclipse Temurin (GPLv2 with
the Classpath Exception), OPSIN (MIT) and centres with the CDK inside its jar (LGPL-2.1-or-later, unchanged;
sources at github.com/SiMolecule/centres and github.com/cdk/cdk); its `README.txt` lists them; for Analyze › Estimated Properties › Predict with pkasolver —
pkasolver (MIT; F. Mayr, M. Wieder, O. Wieder, T. Langer, Front. Chem. 2022, 10, 866585) in its own conda
environment with PyTorch, torch-geometric and RDKit (`tools/pkasolver`); for Structure › Insert Structure from
Image — DECIMER Image Transformer (MIT; K. Rajan, H. O. Brinkhaus, M. I. Agea, A. Zielesny, C. Steinbeck,
"DECIMER.ai: an open platform for automated optical chemical structure identification, segmentation and
recognition in scientific publications", Nat. Commun. 2023, 14, 5045), a Python package installed with pip that
brings TensorFlow and downloads its model on first use (`tools/decimer`); or DECIMER's models converted to ONNX
for Elk_Draw to run itself (weights: K. Rajan, H. O. Brinkhaus, A. Zielesny, C. Steinbeck, "DECIMER V2 Models" and
"DECIMER V2 - Hand drawn Model", Zenodo 8300489 and 10781330, CC BY 4.0, converted to ONNX by
`tools/decimer/export_onnx.py`). If any of them is ever shipped with Elk_Draw, add its licence here.

MolScribe (MIT; Y. Qian, J. Guo, Z. Tu, Z. Li, C. W. Coley, R. Barzilay, "MolScribe: Robust Molecular Structure
Recognition with Image-to-Graph Generation", J. Chem. Inf. Model. 2023, 63, 1925–1934): its checkpoint
swin_base_char_aux_1m converted to ONNX, the second reader of Structure › Insert Structure from Image, run by Elk_Draw
itself with ONNX Runtime. Where the models come with a build they are in `molscribe/onnx` next to the program, with
the licence in `licenses/MolScribe-LICENSE.txt`.

### Online services (used only when the user asks)

- **PubChem** (National Center for Biotechnology Information, U.S. National Library of Medicine;
  https://pubchem.ncbi.nlm.nih.gov) — Reaction › Reagent Table › Look up in PubChem asks the public PubChem PUG
  REST and PUG View services for a compound's CID, name, CAS number, density, boiling and melting point and GHS
  classification. Nothing is sent unless the user clicks Look up and has agreed to what is sent (a structure's
  InChIKey or SMILES, or a reagent's name as written); the look-up can be switched off. No PubChem data is shipped
  with Elk_Draw. PubChem's own data is in the public domain (U.S. government work); some records carry
  information from contributing sources with their own terms, which PubChem lists on each compound page.
  Elk_Draw keeps to NCBI's usage policy (at most five requests a second; Elk_Draw sends at most four, one compound
  at a time) and cites the source as "PubChem CID n" (Kim S. et al., "PubChem 2025 update", *Nucleic Acids Res.*
  2025, 53, D1516–D1525). NCBI does not endorse Elk_Draw.
- **decimer.ai** (Steinbeck-Lab, Friedrich Schiller University Jena; https://decimer.ai, software MIT,
  https://github.com/Steinbeck-Lab/DECIMER.ai) — Structure › Insert Structure from Image, when the user chooses
  "decimer.ai on the web", sends the picture (or PDF) the user pasted or opened to its job API and gets back the
  structures found in it as SMILES; the job is deleted there as soon as the answer has arrived (otherwise the site
  deletes it after an hour). Nothing is sent while "DECIMER on this computer" is chosen. Elk_Draw sends one
  picture at a time; the site allows two jobs per client. Results are cited as DECIMER (Rajan K. et al.,
  *Nat. Commun.* 2023, 14, 5045).

---

## MIT License

Applies to every component listed above as MIT, each under its own copyright line from the table.

```
MIT License

Copyright (c) <the copyright holders listed in the table above>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Other licences

The full texts of the BSD (ANGLE, RDKit, RingDecomposerLib), Boost, MPL-2.0 (Eigen), SIL Open Font License (Inter) and all licences of the native
libraries inside SkiaSharp/HarfBuzzSharp and the .NET runtime are in the `licenses` folder:

| File | Contents |
|---|---|
| `licenses/DotNet-LICENSE.txt` | .NET MIT licence |
| `licenses/DotNet-THIRD-PARTY-NOTICES.txt` | components inside the .NET runtime |
| `licenses/ANGLE-LICENSE.txt` | ANGLE BSD licence (Avalonia's copy) |
| `licenses/Inter-OFL.txt` | SIL Open Font License 1.1 for Inter |
| `licenses/SkiaSharp-HarfBuzzSharp-NOTICES.txt` | Skia, HarfBuzz, FreeType, libpng, zlib and the other native libraries |
| `licenses/RDKit-LICENSE.txt` | RDKit BSD licence |
| `licenses/InChI-LICENSE.txt` | InChI library MIT licence (the official text) |
| `licenses/RingDecomposerLib-LICENSE.txt` | RingDecomposerLib BSD licence |
| `licenses/OnnxRuntime-THIRD-PARTY-NOTICES.txt` | components inside ONNX Runtime (Microsoft's own notice file from the package, unchanged) |
| `licenses/Boost-LICENSE_1_0.txt` | Boost Software License 1.0 |
| `licenses/Eigen-MPL-2.0.txt` | Mozilla Public License 2.0 (Eigen) |
| `licenses/MolScribe-LICENSE.txt` | MolScribe MIT licence (with its models, where a build brings them) |

The Inter font is not modified and not sold on its own.

---

## Trademarks

Elk_Draw reads and writes the CDX and CDXML file formats, from their published specification, to exchange
drawings with other programs. InChI is a trademark of the InChI Trust; Elk_Draw
computes InChI and InChIKey with the official InChI library shipped with it. Other names used to identify file
formats or programs may be trademarks of their owners.

## Keeping this file correct

1. After adding or updating a NuGet package, run in the project folder:
   `dotnet list ChemEditor.sln package --include-transitive > packages.txt`
   — every package listed under Chem.UI ends up in the program and needs a row above.
2. The licence of each package is in `%USERPROFILE%\.nuget\packages\<package>\<version>\` (the
   `.nuspec` file names the licence and copyright; some packages also have LICENSE or
   THIRD-PARTY-NOTICES files — copy those into `licenses`).
3. `src/Chem.UI/Chem.UI.csproj` copies this file and the `licenses` folder into every build
   (all publish scripts, Windows and Mac), so nothing has to be copied by hand.
