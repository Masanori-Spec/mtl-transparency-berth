# MtlTransparencyBerth

[配布ZIPをダウンロード](./MtlTransparencyBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Convert an explicitly understood legacy Wavefront MTL Tr value into the original format's scalar dissolve d, using an exact decimal complement and a reversible text-only patch.**

The original MTL dissolve convention uses d=1 for opacity and d=0 for transparency. Tr is an additional convention used by some software. NVIDIA's OBJ-to-USD mapping describes Tr as the inverse of d (opacity=1−Tr). That interpretation cannot safely be assumed for every producer, especially if both names appear. Only use the conversion when the operator independently knows that the source's Tr means transparency.

In a normal synthetic triangle preflight, Blender 4.3.2 imported Tr=0.75 as Principled Alpha=1.0, whereas d=0.25 became Alpha=0.25. Base Color and transmission remained equal. This is a reader-specific material-attribute compatibility observation, not an assertion that all renderers must support the nonstandard Tr alias.

## Use (Python 3 standard library only, offline)

From the extracted archive, choose new paths:

~~~sh
python3 mtl_transparency_berth.py audit examples/native/00/source.mtldata --tr-is-transparency
python3 mtl_transparency_berth.py normalize examples/native/00/source.mtldata output.mtl receipt.json --tr-is-transparency
python3 mtl_transparency_berth.py restore output.mtl receipt.json original.mtl
~~~

The synthetic source and restored MTL files have .mtldata suffixes to avoid accidental native imports in the formal test suite; ordinary .mtl file paths also work. The tool edits the MTL only. When used with an existing OBJ, keep its geometry unchanged and arrange for it to reference the verified resulting MTL using the existing local workflow. The utility does not open or rewrite an OBJ, copy textures or resolve external references.

- Audit returns a JSON report (material names, exact rational opacity, material semantic hash, byte hashes and proposed patches) without writing files.
- Normalize converts each unambiguously authorized Tr to d and replaces its scalar with the exact decimal value of 1−Tr. Every other byte, including comments, whitespace, line endings, names and RGB values, is retained. Materials with standard d or no opacity directive are unchanged.
- Restore checks the candidate digest, applies the inverse patch tokens, re-parses the original and replays the complete normalization/receipt. Exact equality is required.
- --tr-is-transparency is mandatory when any Tr is present. An accepted ordinary d/default-only file passes through unchanged without a flag. The tool never decides the convention from values, appearance or directive order.
- Existing outputs are never overwritten. Semantic HOLD produces no file. The two new files are written separately (receipt first); I/O failure may leave a partial pair. Keep the original until both are verified, and use new paths to retry.

## Scope / HOLD

- ASCII plain MTL, uniform LF or CRLF line endings, optional final newline, comments and simple spaces/tabs. ≤1,000,000 bytes, ≤128 materials, line length ≤512 bytes.
- Simple case-sensitive material names (letters followed by alphanumeric/underscore/dot/hyphen); names that differ only by case are also conservatively held. Explicit Kd RGB required. Ka, Ks RGB components, scalar Ns (0..1000), illum 0/1/2, d or Tr (0..1) only. RGB components 0..1. Decimal lexemes (including bounded exponent forms) are read as exact rational values.
- At most one opacity authority per material. d and Tr together, duplicate directives or material names, ambiguous values, undefined material context, d -halo, omitted RGB components, alternate spectral/XYZ color forms, and unknown or active directives HOLD, even if two opacity entries would numerically agree.
- All texture maps (including map_d), external references, PBR extensions, refractive/physical glass/illum models beyond 0/1/2, Ni/Tf and other complex material fields are outside the scope. No textures, file loading, lamps, rendering or simulation performed by the product.

Ordinary abstract display geometry/material editing only, not physically based optical transparency, manufacturing or safety simulation. The guarantee is the scalar opacity under the explicitly declared convention and preserved MTL bytes, not an equivalent shader graph for arbitrary implementations, render layers, depth sorting or actual optical transmission.

## Exact arithmetic and inverse

A decimal Tr in [0,1] is an exact terminating rational T. The desired scalar d is 1−T, also terminating. Compute the rational complement, then serialize the exact finite decimal without rounding, changing only the Tr keyword and value token. If the input contains "Tr" in a comment, those comment bytes are not touched. Existing properties and material definitions retain their order.

The receipt stores the original and replacement token bytes and source/candidate offsets, exact rational opacities, semantics digest and original/candidate hashes. It contains no second copy of the MTL. Restoration replaces the checked new tokens with the original ones at the recorded candidate offsets and then replays normalization; both the candidate and the derived receipt must match completely. This is checked provenance, not encryption or a signature.

## Existing approaches and verification

Full OBJ/MTL importers implement their own material conventions, and NVIDIA documents translation from Tr to an inverse opacity for USD. A simple script or editor could replace Tr manually. This project instead requires explicitly established semantics, restricts to ordinary unambiguous passive material fields, computes exact decimal complements, preserves every remaining byte and delivers a checked inverse. It complements other material-slot and geometry tools; it does not reassign materials or change geometry.

Verification details（配布ZIP内: docs/verification.md）: 1,200 independent synthetic material tables, 4,822 materials, 1,270 conversions and 2,540 token patch records; 1,066,323 original bytes exactly restored. Additional exact opacity grid 0..1 in 0.001 increments, all 1,001 matches. 35 input and 17 receipt HOLDs. Formal native suite: 24 normal candidate/independent normal reference OBJ+MTL pairs, 96 actual imports using Blender 4.3.2 and Godot 4.8. 288 material instances and 864 vertices, same triangle/material assignments and imported alpha/base-color values. VTK preflight did not establish MTL association, so it is not counted. No source/HOLD MTL is opened in formal native imports.

Primary documentation:
- [Original Alias/Wavefront MTL file format (historical specification)](https://www.fileformat.info/format/material/)
- [NVIDIA official Wavefront-to-USD conceptual mapping, including Tr](https://docs.omniverse.nvidia.com/usd/latest/technical_reference/conceptual_data_mapping/obj-usd-concept-mapping.html)
- [Library of Congress MTL format description](https://www.loc.gov/preservation/digital/formats/fdd/fdd000508.shtml)
- [Blender OBJ import manual](https://docs.blender.org/manual/en/4.3/files/import_export/obj.html)

All fixtures are newly generated abstract triangles and passive material tables. No external assets, personal data or audio. The tool requires Python 3 only; formal native replay additionally uses locally installed Blender and Godot. MIT.
