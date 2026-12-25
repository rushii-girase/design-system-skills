# Pocket Instrument — Android Views, Canvas & RemoteViews Reference

Production-tested patterns for **Android XML Views + Material Components (`1.12.0`) + `Canvas` + `RemoteViews` (`minSdk >= 26`)**.

---

## 1. Dual-Attribute Font XML (`res/font/space_grotesk.xml`, `res/font/jetbrains_mono.xml`)

Declare **both** `android:*` and `app:*` attributes on every `<font>` entry so framework `TextView`s, AppCompat/Material views, `RemoteViews` (`android:fontFamily` on API 26+), and `ResourcesCompat.getFont()` for `Canvas` resolve identical weights:

```xml
<?xml version="1.0" encoding="utf-8"?>
<font-family xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <font
        android:font="@font/jetbrains_mono_regular"
        android:fontStyle="normal"
        android:fontWeight="400"
        app:font="@font/jetbrains_mono_regular"
        app:fontStyle="normal"
        app:fontWeight="400" />
    <font
        android:font="@font/jetbrains_mono_bold"
        android:fontStyle="normal"
        android:fontWeight="700"
        app:font="@font/jetbrains_mono_bold"
        app:fontStyle="normal"
        app:fontWeight="700" />
</font-family>
```

---

## 2. `14dp` OLED Dot-Matrix Faceplate (`PocketDotGridDrawable`)

Draw `#080808` + `14dp`-spaced `0.85dp` `#24FFFFFF` dots directly in a `Drawable` applied to the root window/container:

```kotlin
class PocketDotGridDrawable(context: Context) : Drawable() {
    private val d = context.resources.displayMetrics.density
    private val pitch = 14f * d
    private val radius = 0.85f * d
    private val bgPaint = Paint().apply { color = Color.parseColor("#080808") }
    private val dotPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.parseColor("#24FFFFFF") }

    override fun draw(canvas: Canvas) {
        val b = bounds
        canvas.drawRect(b, bgPaint)
        var y = b.top + pitch / 2f
        while (y < b.bottom) {
            var x = b.left + pitch / 2f
            while (x < b.right) {
                canvas.drawCircle(x, y, radius, dotPaint)
                x += pitch
            }
            y += pitch
        }
    }
    override fun setAlpha(alpha: Int) { dotPaint.alpha = alpha }
    override fun setColorFilter(colorFilter: ColorFilter?) { dotPaint.colorFilter = colorFilter }
    @Deprecated("Deprecated in Java")
    override fun getOpacity(): Int = PixelFormat.OPAQUE
}
```

---

## 3. Machined Components (`InstrumentSwitch`, `SegmentedRack`, `InstrumentDialog`)

**Rectangular Slide Switch (`MaterialSwitch`):**
Null out Material's default tints/decorations in style XML (`thumbTint="@null"`, `trackTint="@null"`, `thumbIcon="@null"`, `trackDecoration="@null"`) and bind `<selector>` drawables:
- Track (`44×24dp`, `6dp` radius): Off `#181818` + `1dp #33FFFFFF`; On `#2A1410` + `1dp #FF4D2D`.
- Thumb (`16×16dp`, `4dp` radius): Off `#8E8E93`; On `#FF4D2D`.

**Module Card (`MaterialCardView`):**
`app:cardBackgroundColor="#111111"`, `app:cardCornerRadius="10dp"`, `app:cardElevation="0dp"`, `app:strokeColor="#26FFFFFF"`, `app:strokeWidth="1dp"`.

**Dialog (`MaterialAlertDialogBuilder`):**
In `dialog.create()`, cast `dialog.window?.decorView` or background `(background as? MaterialShapeDrawable)` to apply `10dp` corners, `#111111` fill, `1dp #44FFFFFF` stroke, and `0.8f` dim amount.

---

## 4. Custom `Canvas` 40-Tick Radial Gauge

```kotlin
private val strokePx = 6.5f * resources.displayMetrics.density
private val tickCount = 40

private val activePaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
    style = Paint.Style.STROKE
    strokeWidth = strokePx
    strokeCap = Paint.Cap.BUTT
    color = Color.parseColor("#FF4D2D")
}

private val monoPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
    color = Color.parseColor("#FAFAFA")
    textAlign = Paint.Align.CENTER
    typeface = ResourcesCompat.getFont(context, R.font.jetbrains_mono_bold)
    fontFeatureSettings = "tnum"
}
```
Draw `40` radial ticks along the `270°` sweep (`135°` start), illuminating ticks up to `progress * tickCount` in `#FF4D2D` and remaining ticks in `#24FFFFFF`.

---

## 5. `RemoteViews` Home-Screen Widgets & Safe Theme Switching

1. **1×1 Quick-Tile States (`12dp` radius, `1dp` border):**
   - Off: `#111111` fill, `1dp #26FFFFFF` stroke, `#8E8E93` icon/label, `#52525B` LED dot.
   - On: `#2A1410` fill, `1dp #FF4D2D` stroke, `#FF4D2D` icon + `6dp` top-right LED dot, `#FAFAFA` label.
2. **Zero `?attr/` in widget XML or drawables:** Swap static drawables via `views.setInt(R.id.widget_root, "setBackgroundResource", bgRes)`.
3. **Custom `@font/` in XML works on API 26+:** Use `android:fontFamily="@font/space_grotesk"` and `@font/jetbrains_mono` on widget `TextView`s.
4. **Full `updateAppWidget()` only for Bitmaps:** Never call `partiallyUpdateAppWidget()` when pushing `Bitmap`s (leaks prior bitmap IPC allocations). Keep total bitmap bytes per update under `1.5 × screenWidth × screenHeight × 4`.
5. **Safe Live Theme Switching:** Dismiss any open dialog first, save state and refresh widgets on a background executor using `applicationContext` (wrapped in `try/catch`), then restart the activity via `Intent` (`FLAG_ACTIVITY_CLEAR_TOP or FLAG_ACTIVITY_NEW_TASK`) + `finish()` instead of `Activity.recreate()`.
