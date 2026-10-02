# Editing the binaries

The shipped TTFs in `fonts/ttf/` are the reference. The UFOs in `sources/` were extracted
from them and are kept in step by hand; there is no build that turns the UFOs back into
the shipped files. Every fix so far has been made by patching the four binaries with
[fontTools](https://github.com/fonttools/fonttools) and then applying the same change to the
two UFOs.

Read [sources/README.md](https://github.com/naver/d2-coding-font/blob/master/sources/README.md)
first.

## Ground rules

1. **Change only what the fix needs.** A commit should be able to say which tables changed
   and that every other table is byte identical to the previous version. Check it; do not
   assume it (see [Verifying a change](Verifying-a-Change)).
2. **Patch all four files.** Regular and Bold, standard and ligature. The standard and
   ligature builds must keep byte identical `glyf`, `loca`, `hmtx`, `cmap`, `maxp` and
   `hhea`.
3. **Never move a glyph ID.** Append new glyphs at the end of the glyph order. Leave glyphs
   you no longer need in place and unmap them instead of deleting them.
4. **Keep the UFOs in step** in the same commit.
5. **Regenerate the specimen page data** (`site/tools/build-data.py`) in the same commit, so
   the page shows the fonts that are in the repository.
6. Write a `CHANGELOG.md` entry under `## Unreleased`.

## fontTools traps

fontTools rewrites more than you asked for unless you stop it. All of these happened while
preparing 1.3.4.

### Bounding box recalculation re-encodes every glyph

`TTFont(path)` defaults to `recalcBBoxes=True`. On save, that expands and recompiles every
glyph in `glyf` to recompute bounds, and fontTools encodes glyph data differently from the
original compiler. The result was 11,000+ glyphs with different bytes and identical
outlines. Always open with:

```python
font = TTFont(path, recalcBBoxes=False)
```

and call `glyph.recalcBounds(font["glyf"])` yourself on the glyphs you change.

### Reading a glyph marks it for recompilation

`font["glyf"][name]` decompiles that glyph, and a decompiled glyph is written back
re-encoded even if you did not modify it. If you only need to read a glyph, for example to
copy it, read it from a second instance:

```python
reference = TTFont(path)
copy_of_tilde = copy.deepcopy(reference["glyf"]["similar"])
```

### Glyph padding

Original glyph data is padded to 4 bytes; glyphs written by fontTools are not. With
`recalcBBoxes=False` untouched glyphs keep their original bytes, including the padding, so
leave `glyf.padding` at its default. Setting it to 4 re-pads glyphs that an earlier fix
wrote unpadded.

### cmap recompilation

Changing any entry recompiles the whole `cmap`, and fontTools packs format 4 segments more
tightly than the original (the table shrank from 134 KB to 62 KB). The mapping is the same,
so this is acceptable when you remove or add many entries. For a single remap it is cleaner
to patch the raw bytes. In 1.3.4, U+301C had a one character segment in the format 4
subtable, so only its `idDelta` changed, plus one `glyphIdArray` entry in the Mac Korean
format 2 subtable. Either way, compare every subtable before and after (snippet in
[Verifying a change](Verifying-a-Change)).

### GSUB recompilation

Touching `font["GSUB"]` recompiles it and fontTools shares identical subtables, so the
table shrinks (38 KB to 17 KB when `liga` was added). That is fine as long as shaping is
unchanged; verify with HarfBuzz over the full ligature list.

### Glyph names are invented

`post` is format 3, so the names you see in fontTools are derived on load and can change
when the `cmap` changes. Look glyphs up through the `cmap` or by GID in scripts that touch
the binaries. See [Font file primer](Font-File-Primer#glyph-names).

## Recipes

### Change a glyph's width and center it

```python
import copy
from fontTools.ttLib import TTFont

font = TTFont(path, recalcBBoxes=False)
glyf, hmtx = font["glyf"], font["hmtx"]
name = font.getBestCmap()[0x2615]

glyph = copy.deepcopy(glyf[name])
glyph.coordinates.translate((250, 0))   # 500 -> 1000, so move by half the difference
glyph.recalcBounds(glyf)
glyf[name] = glyph
hmtx[name] = (1000, glyph.xMin)          # lsb must match xMin
font.save(path)
```

Check first that the glyph is not shared with another code point
(`list(cmap.values()).count(name) == 1`) and is not used as a component of a composite.

### Give a code point its own glyph

```python
order = font.getGlyphOrder()
order.append("uni301C")
font.setGlyphOrder(order)
font["glyf"].glyphOrder = order
font["glyf"]["uni301C"] = new_glyph
font["hmtx"]["uni301C"] = (1000, new_glyph.xMin)
# then point the cmap entries at it, including Mac subtables if they map the character
```

### Unmap characters

```python
for sub in font["cmap"].tables:
    if sub.isUnicode():
        for cp in codepoints:
            sub.cmap.pop(cp, None)
```

### Register lookups under another feature

The `liga` feature was added by copying the `calt` feature record and appending its index
to every language system that had `calt`:

```python
import copy
from fontTools.ttLib.tables import otTables as ot

gsub = font["GSUB"].table
calt = next(r for r in gsub.FeatureList.FeatureRecord if r.FeatureTag == "calt")
liga = ot.FeatureRecord()
liga.FeatureTag = "liga"
liga.Feature = copy.deepcopy(calt.Feature)
gsub.FeatureList.FeatureRecord.append(liga)   # keep feature records sorted by tag
gsub.FeatureList.FeatureCount = len(gsub.FeatureList.FeatureRecord)
index = len(gsub.FeatureList.FeatureRecord) - 1
for script in gsub.ScriptList.ScriptRecord:
    for ls in [script.Script.DefaultLangSys] + [r.LangSys for r in script.Script.LangSysRecord]:
        ls.FeatureIndex.append(index)
        ls.FeatureCount = len(ls.FeatureIndex)
```

### Version records

When the change is part of a release, set `name` ID 5 and `head.fontRevision` in all four
files. See [Font file primer](Font-File-Primer#version-records). Between releases, leave them
alone.

## Keeping the UFOs in step

The UFOs are around 130 MB each. Loading them with defcon works but is slow; small text
edits to the XML keep the diff minimal and are easy to review.

| Change | Files |
|---|---|
| width or outline | `glyphs/<name>.glif`: `<advance width>` and the `<point x=...>` values |
| new glyph | new `.glif`, a key in `glyphs/contents.plist` (sorted by glyph name), the name appended to `public.glyphOrder` in `lib.plist` |
| cmap | `<unicode hex="..."/>` lines in the `.glif` files |
| features | `features.fea` |
| version | `fontinfo.plist` (name records, `openTypeNameVersion`, `versionMinor`), `public.openTypeHeadModified` in `lib.plist` |

The `.glif` file name is not always the glyph name: `uni25FD` is stored as
`uni25F_D_.glif`. Look the file up in `contents.plist`.

`features.fea` was decompiled from the binary. It does not compile with feaLib as it
stands, because the `aalt` blocks contain `script` statements. To test a change to the
other features, strip the `aalt` blocks and compile onto a copy of the binary with the UFO
glyph order:

```python
import plistlib, re
from fontTools.feaLib.builder import addOpenTypeFeaturesFromString
from fontTools.ttLib import TTFont

order = plistlib.load(open("sources/D2Coding-Regular.ufo/lib.plist", "rb"))["public.glyphOrder"]
fea = open("sources/D2Coding-Regular.ufo/features.fea").read()
fea = re.sub(r"feature aalt \{.*?\} aalt;\n", "", fea, flags=re.S)
font = TTFont("fonts/ttf/D2Codingligature-Regular.ttf")
font.setGlyphOrder(order)
del font["GSUB"]
addOpenTypeFeaturesFromString(font, fea, tables={"GSUB"})
```

Then shape the same strings with this font and with the shipped binary and compare.

To check outlines and widths, compare the UFO and the binary point by point with
`RecordingPointPen`, matching glyphs by GID through `public.glyphOrder`.
