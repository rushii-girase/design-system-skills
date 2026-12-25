# M3 Expressive Bento — Android Views, Canvas & RemoteViews Reference

Production-tested patterns for **Android XML Views + Material Components (`1.12.0`) + `Canvas` + `RemoteViews` (`minSdk >= 26`)** without Jetpack Compose or extra Gradle dependencies.

---

## 1. Dual-Attribute Font XML (`res/font/outfit.xml`, `res/font/inter.xml`)

Declare **both** `android:*` and `app:*` attributes on every `<font>` entry so framework `TextView`s, AppCompat/Material views, `RemoteViews` (`android:fontFamily` on API 26+), and `ResourcesCompat.getFont()` for `Canvas` resolve identical weights:

```xml
<?xml version="1.0" encoding="utf-8"?>
<font-family xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <font
        android:font="@font/outfit_bold"
        android:fontStyle="normal"
        android:fontWeight="700"
        app:font="@font/outfit_bold"
        app:fontStyle="normal"
        app:fontWeight="700" />
    <font
        android:font="@font/outfit_extrabold"
        android:fontStyle="normal"
        android:fontWeight="800"
        app:font="@font/outfit_extrabold"
        app:fontStyle="normal"
        app:fontWeight="800" />
</font-family>
```

---

## 2. Borderless Bento Card & Pill Controls (XML)

```xml
<!-- Hero Bento Card (32dp radius, borderless, minHeight for font scaling) -->
<com.google.android.material.card.MaterialCardView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:minHeight="180dp"
    app:cardBackgroundColor="#D0BCFF"
    app:cardCornerRadius="32dp"
    app:cardElevation="0dp"
    app:strokeWidth="0dp">
    <!-- Pair text/pills with #1D192B dark plum ink -->
</com.google.android.material.card.MaterialCardView>

<!-- Standard 2x2 Bento Tile (28dp radius, borderless, minHeight) -->
<com.google.android.material.card.MaterialCardView
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:minHeight="172dp"
    app:cardBackgroundColor="#211F26"
    app:cardCornerRadius="28dp"
    app:cardElevation="0dp"
    app:strokeWidth="0dp" />
```

**Plump Capsule Switch (`MaterialSwitch`):**
- Null out default Material `trackDecoration` if using custom `<selector>` drawables (`app:trackDecoration="@null"`), or tint with `#2B2930` (off) / `#D0BCFF` (on) track and `#938F99` (off) / `#1D192B` (on) thumb, `999dp` capsule geometry.

---

## 3. Custom `Canvas` Ring Gauge & Bezier Chart

```kotlin
private val strokePx = 11f * resources.displayMetrics.density

private val trackPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
    style = Paint.Style.STROKE
    strokeWidth = strokePx
    strokeCap = Paint.Cap.ROUND
    color = Color.argb(0x26, 0xB8, 0xF2, 0xE6) // 15% Mint track
}

private val activePaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
    style = Paint.Style.STROKE
    strokeWidth = strokePx
    strokeCap = Paint.Cap.ROUND
    color = Color.parseColor("#B8F2E6")
}

private val heroTextPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
    color = Color.parseColor("#E6E0E9")
    textAlign = Paint.Align.CENTER
    typeface = ResourcesCompat.getFont(context, R.font.outfit_extrabold)
    fontFeatureSettings = "tnum"
}
```

- **Line Charts:** Use `Path.cubicTo(...)` with a `3dp` `Paint.Cap.ROUND` stroke and a `LinearGradient` fill (`0x44` → `0x00` alpha) inside a borderless `#1B1920` (`20dp` radius) plot frame.

---

## 4. Spring Press Helper (`ExpressiveMotion`)

```kotlin
object ExpressiveMotion {
    fun attachSpringPress(view: View) {
        val scale = Settings.Global.getFloat(
            view.context.contentResolver,
            Settings.Global.ANIMATOR_DURATION_SCALE, 1f
        )
        if (scale == 0f) return

        view.setOnTouchListener { v, event ->
            when (event.actionMasked) {
                MotionEvent.ACTION_DOWN -> v.animate()
                    .scaleX(0.96f).scaleY(0.96f)
                    .setDuration(60L)
                    .setInterpolator(DecelerateInterpolator())
                    .start()
                MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> v.animate()
                    .scaleX(1f).scaleY(1f)
                    .setDuration(220L)
                    .setInterpolator(OvershootInterpolator(1.6f))
                    .start()
            }
            false // preserve click/ripple listeners
        }
    }
}
```

---

## 5. `RemoteViews` Home-Screen Widgets

1. **Zero `?attr/` in widget XML or drawables:** `AppWidgetHost` inflates in the launcher's theme, not the app's. Use static drawables (`24dp`–`28dp` radius, `#211F26`, `0dp` stroke) and swap them via `views.setInt(R.id.widget_root, "setBackgroundResource", bgRes)`.
2. **Custom `@font/` in XML works on API 26+:** Set `android:fontFamily="@font/outfit"` and `android:fontFamily="@font/inter"` directly on widget `TextView`s (using the dual-attr font XML above).
3. **Full `updateAppWidget()` only for Bitmaps:** Never call `partiallyUpdateAppWidget()` when pushing `Bitmap`s (it leaks prior bitmap IPC allocations). Keep total bitmap bytes per update under `1.5 × screenWidth × screenHeight × 4`.

---

## 6. Safe Live Theme Switching

Calling `Activity.recreate()` immediately after `dialog.dismiss()` can crash on OEM skins (e.g., ColorOS). Instead:

```kotlin
val appCtx = activity.applicationContext
dialog.dismiss()
saveThemeSelection(appCtx, newMode)
refreshWidgetsSafely(appCtx) // run on background executor wrapped in try/catch(Throwable)

val restart = Intent(activity, activity::class.java).apply {
    addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_NEW_TASK)
}
activity.startActivity(restart)
activity.overridePendingTransition(android.R.anim.fade_in, android.R.anim.fade_out)
activity.finish()
```
