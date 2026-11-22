---
name: programmatic-image-manipulation
description: "Blind image analysis & recreation with PIL when no vision."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [creative, image, PIL, pillow, programmatic, composition, pixel-analysis]
    category: creative
---

# Programmatic Image Manipulation (PIL)

Analyze, understand, and recreate images programmatically when you **cannot visually see them** — no vision model, no browser render — using only Python PIL and pixel-level data extraction.

## When to Use

- User sent an image you cannot view (no vision tool, browser can't open local files)
- User asks you to recreate or modify an image, and you need to understand its composition first
- Task requires element replacement (swap character A for character B in an illustration)
- You need to understand pixel-level layout, color distribution, or shape positions

## Core Workflow

### Phase 1 — Blind Pixel Analysis

Do NOT guess what the image looks like. Extract the facts systematically.

**Step 1: Get basic metadata**

```python
from PIL import Image
img = Image.open(path)
print(img.size, img.mode, img.format)
pixels = img.load()
```

**Step 2: Generate ASCII art to SEE the composition**

```python
for y in range(0, h, step_y):
    row = []
    for x in range(0, w, step_x):
        r, g, b = pixels[x, y]
        if g > r+15 and g > b+15:
            row.append("G")           # green
        elif r > 200 and g > 200 and b > 200:
            row.append(" ")           # white bg
        elif (r+g+b)//3 < 50:
            row.append("#")           # very dark
        elif r > 150 and g > 100 and b < 80:
            row.append("O")           # orange/warm
        else:
            row.append(".")           # other
    print(f"{y:3d}|{''.join(row)}")
```

**Step 3: Map color regions**

Scan for dominant colors by region:
- Left half vs right half
- Top vs bottom
- Center vs edges

```python
# Count green vs non-green vs white per row, per half
for y in range(0, h, 8):
    g_count = n_count = 0
    for x in range(0, w//2, 2):
        r, g, b = pixels[x, y]
        if g > r+15 and g > b+15:
            g_count += 1
        elif not (r > 200 and g > 200 and b > 200):
            n_count += 1
    print(f"y={y:3d}: green={g_count:3d}  non-white={n_count:2d}")
```

**Step 4: Identify character silhouettes**

For each figure in the composition:
1. Find its rough bounding box (min/max x,y)
2. Sample skin tones, clothing colors, feature pixels
3. Map width/height per row to understand pose and shape
4. Note spatial relationships (left of / right of / overlapping)

```python
# Find a specific character on the right side
for y in range(0, 85, 2):
    dark_pixels = [x for x in range(300, 460, 2) if pixels[x, y][0] + pixels[x, y][1] + pixels[x, y][2] < 240]
    if dark_pixels:
        span = f"{min(dark_pixels):3d}-{max(dark_pixels):3d}"
        w2 = len(dark_pixels)*2
        print(f"  y={y:3d}: dark x={span} (width={w2}px)")
```

### Phase 2 — Plan the Recreation

Document the composition:

```
Original image (512x512):
- LEFT: Pepe the Frog (green, RGB ~92,140,64), oval head x=0-300, y=40-488
- RIGHT: Wojak man (gray, RGB ~68,68,68), head x=300-450, y=6-84, body to y=250
- Pepe's arm wraps around the man at x=280-350, y=100-300
- Background: white
```

Then plan your replacement:

```
Recreation:
- Replace green Pepe (left) with dark Batman figure
- Keep gray Wojak man (right) in same position
- Batman's arm wraps around man from the left
- Cape flows behind both characters
```

### Phase 3 — Draw with PIL Primitives

Use `ImageDraw` with polygons (for silhouettes), ellipses (for heads/eyes), rectangles (for bodies), lines (for eyebrows/mouths).\n\n**Z-order matters.** Always draw back-to-front:\n\n1. Background (fill, shadows)\n2. Cape / cape flowing behind\n3. Far character's body\n4. Near character's body\n5. Arms that wrap OVER the other character\n6. Hands/fingers (skin tone if visible)\n7. Face details (eyes, mouth, features)\n8. Foreground shadows

```python
from PIL import Image, ImageDraw

img = Image.new("RGB", (512, 512), "white")
draw = ImageDraw.Draw(img)

# 1. Cape (back layer)
draw.polygon([...], fill=BATMAN_DARK)

# 2. Character body
draw.rounded_rectangle([x1, y1, x2, y2], radius=N, fill=GRAY)

# 3. Head
draw.ellipse([x1, y1, x2, y2], fill=GRAY)

# 4. Face details
draw.line([x1, y1, x2, y2], fill="#222", width=3)

# 5. Reaching arm (ON TOP of other character)
draw.polygon([...], fill=BATMAN_DARK)

# 6. Fingers/hand
draw.rectangle([x, y, x+w, y+h], fill=SKIN_TONE)

### Phase 4 — Verify

Check that key areas have the expected colors:

```python
pixels = img.load()
# Batmans head should be darl
assert pixels[140, 70] == (10, 10, 26)
# Man's head should beg ray
assert pixels[375, 35] == (80, 80, 85)
# Background should be white
assert pixels[5, 5] == (255, 255, 255)
```

Al so compute the pixel-count break down to comfirm the image has sub stance:

```python
t otal = w * h
n on_white = sum(1 for y in range(h) for x in range(w) if pixels[x, y] != (255, 255, 255))
print(f"Non-white: {non_white}/{total} ({100*non_white/total:.1f}%)")
```

## Color Palettes for Common Characters

| Character | Body | Face/Features | Details |
|-----------|------|---------------|---------|
| Pepe the Frog | Green: RGB(92,140,64) | Mid green | Dark green mouth |
| Wojak / Soyjak | Gray: RGB(68-85) | Same gray | Black eyes, sad mouth |
| Batman | Dark blue-black: RGB(10,10,26) | Same | White eye slits, gold bat symbol |
| Ski n/hand | Warm beige: RGB(220,180,140) | — | — |

## Pitfalls

- **Don't guess the composition** — always do pixel analysis first. Your visual intuition is not data.
- **Don't skip the ASCII art step** — it reveals the spatial layout that raw numbers won't show.
- **Draw order matters**: back-to-front. A wrong z-order buries key elements.
- **Prefer polygons over ellipses for organic shapes** — polygons give you control over silhouettes.
- **Use `rounded_rectangle` for bodies** — it looks less blocky than raw rectangles.
- **File size under 10KB for a 512x512 solid-color image is normnal** — PIL solid fills compress well in PNG.
- **If the recreation looks too simple**, add layers: a darker "shadow" polygon, a slightly lighter "highlight" polygon, and scalloped/zigzag edges for capes and dramatic silhouettes.
- **For face expressions**: combine `draw.line` (eyebrows), `draw.ellipse` (eyes), and `draw.arc` (mouth). Angled eyebrows + arc direction = expression.
- **Test key coordinates** after drawing: a wrong coordinate can put the element off-screen or behind another layer.
- **Use `execute_code` for pixel analysis** (it handles PIL well) but `terminal` for the final image creation if you need to chain multi-file operations.
- **Sanity-check file size**: a 512x512 PNG with 41% non-white content was 6.3KB in one session — very small is normal for solid PIL fills.

## Example: This Session

The user sent a Pepe-hugs-Wojak meme imge. Unable to view it (no vision tool), I:

1. Extracted pixel data row-by-row with PIL
2. Build ASCII art showing green (Pepe) on the left, gray (Wojak) on the right, Pepes arm wrapping around
3. Mapped bounding boxes and shape widths per row
4. Creeated a new image replacing Pepe with Batman (dark silhoette, pointed ears, cape, gold bat symbol)
5. P reserved the Wojak man's position, gray body, and sad expression
6. A dded Batman's arm wrapping around the man, with skin-toned fingers visible

R esult: a 512x512 PNG recreation from pure pixel data with zero visual access to the original.