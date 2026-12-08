# Korean text shows empty boxes: check your font's glyph set

Unicode has 11,172 precomposed Hangul syllables (U+AC00 to U+D7A3, https://www.unicode.org/charts/PDF/UAC00.pdf). To save memory, many game fonts and TextMeshPro atlases include only the 2,350 common syllables of KS X 1001. A name such as 똠, or slang such as 뷁, then renders as a box.

Check before release:

1. Collect every character used in your Korean strings, including names and patch notes.
2. Compare that set with the font's character map.
3. Add the missing characters to the atlas (Font Asset Creator, Custom Characters).
4. Think about player input. Chat and nicknames can contain any of the 11,172.

A short script for step 1:

    import sys
    text = open(sys.argv[1], encoding="utf-8").read()
    print("".join(sorted({c for c in text if "\uac00" <= c <= "\ud7a3"})))

A free checker that reads your .ttf or .otf in the browser and lists what is missing:

<https://manitools.pages.dev/tools/korean-font-glyph-checker/?utm_source=github>
