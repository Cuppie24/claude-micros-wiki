# WinForms: a one-character symbol in a Label with `TextAlign = MiddleCenter` is not centered

**Symptom** — a small fixed-size `Label` used as a badge (e.g. 22×22, back color + border) shows a symbol such as «+», «●»,
«■», «*» visibly off-center, usually low, with «*» near the top. Changing `TextAlign`, `Padding`, or `UseCompatibleTextRendering`
does not fix it. Hit in CWATIS `WhMovementStageControl.lblStageSymbol` (document stage badge).

**Cause** — `MiddleCenter` centers the font's **line box** (ascent + descent, plus the glyph's advance width and side
bearings), not the glyph's ink. A symbol occupies only part of that box, at a position the font decides, so it lands
off-center by a few pixels. This isn't a bug, but WinForms has no "center by glyph bounds" option.

**Fix** — draw the symbol yourself in the label's `Paint`, centered on its measured ink bounds:

1. Keep the symbol in a field and set `label.Text = ""`. Otherwise the Label paints it first, at the wrong place.
2. Measure the ink once per symbol + font. Draw it with `TextRenderer.DrawText(g, s, font, Point.Empty, Color.Black,
   NoPadding | SingleLine | NoPrefix)` into a white offscreen `Bitmap`, then scan for non-white pixels (R+G+B < 600). Cache
   the resulting rectangle.
3. In `Paint`: `origin = (rect.Width - ink.Width) / 2 - ink.Left`, and the same for Y. Then call `TextRenderer.DrawText` with
   the **same flags** at that point.

Pitfalls tried and rejected:
- **`GraphicsPath.AddString` + `GetBounds`:** centers exactly, but GDI+ paths have no hinting, so bold glyphs come out
  visibly thinner and smaller than the Label's own text.
- **`TextRenderer.DrawText` overload with a back color:** this switches on ClearType, adding color fringes and a lighter weight.
  Use the overload without a back color, as the Label itself does.

Reference implementation: CWATIS `Features/Warehouse/Movement/View/SubView/WhMovementStageControl.cs`
(`lblStageSymbol_Paint`, `InkBounds`).
