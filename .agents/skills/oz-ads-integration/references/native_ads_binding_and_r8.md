# Native Ad Resource Binding, Layouts & R8 ProGuard Optimization

This document covers how native ads are laid out and bound in the Oz Ads SDK, how to prevent release-build shrinking bugs, and how to write clean, reusable XML templates.

---

## 1. Native Ad View Structure

Every native ad layout requires Google AdMob's `NativeAdView` as the root element containing child views for standard ad assets:
- Headline (`TextView`)
- Body / Secondary text (`TextView`)
- Call to Action button (`MaterialButton` / `TextView` / `Button`)
- App Icon (`ImageView`)
- Media Content (`com.google.android.libraries.ads.mobile.sdk.nativead.MediaView` for pure GMA Next-Gen, or `com.google.android.gms.ads.nativead.MediaView` if legacy `play-services-ads` is included)
- Ad Attribution badge / AdChoices (`TextView` / `com.google.android.gms.ads.nativead.AdChoicesView`)

### Standard XML Layout Example (`custom_native_admob_medium.xml`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.google.android.gms.ads.nativead.NativeAdView 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:padding="8dp">

    <com.google.android.material.card.MaterialCardView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:cardCornerRadius="16dp"
        app:cardElevation="2dp"
        app:strokeColor="#ECEFF1"
        app:strokeWidth="1dp">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="12dp">

            <!-- Top Row: Icon + Headline + Ad Badge -->
            <RelativeLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content">

                <ImageView
                    android:id="@+id/ad_app_icon"
                    android:layout_width="44dp"
                    android:layout_height="44dp"
                    android:layout_alignParentStart="true"
                    android:contentDescription="Ad icon" />

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_toEndOf="@id/ad_app_icon"
                    android:layout_marginStart="10dp"
                    android:orientation="vertical">

                    <TextView
                        android:id="@+id/ad_headline"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:fontFamily="@font/quicksand_bold"
                        android:textSize="15sp"
                        android:textColor="#263238" />

                    <TextView
                        android:id="@+id/ad_body"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:textSize="12sp"
                        android:textColor="#78909C" />
                </LinearLayout>
            </RelativeLayout>

            <!-- Media Container -->
            <com.google.android.gms.ads.nativead.MediaView
                android:id="@+id/ad_media"
                android:layout_width="match_parent"
                android:layout_height="180dp"
                android:layout_marginTop="8dp" />

            <!-- Call to Action Button -->
            <com.google.android.material.button.MaterialButton
                android:id="@+id/ad_call_to_action"
                android:layout_width="match_parent"
                android:layout_height="44dp"
                android:layout_marginTop="8dp"
                android:fontFamily="@font/quicksand_bold"
                android:textColor="#FFFFFF"
                app:backgroundTint="#E65100"
                app:cornerRadius="22dp" />

        </LinearLayout>
    </com.google.android.material.card.MaterialCardView>
</com.google.android.gms.ads.nativead.NativeAdView>
```

---

## 2. R8 / Resource Shrinking Hazard & Protection

### The Problem
In `OzAdmobNativeAd`, view components are dynamically resolved at runtime by looking up string identifiers via:
```kotlin
context.resources.getIdentifier(idName, "id", packageName)
```
When building release APKs with `minifyEnabled true` and `shrinkResources true`, R8's resource shrinker looks for direct static compile-time references (`R.id.ad_headline`). Because string literals passed to `getIdentifier()` are invisible to static analysis, R8 will **strip or rename** the view IDs from compiled resources.

At runtime, `getIdentifier()` returns `0`, and the ad displays with empty headlines, missing CTA buttons, or unclickable areas, severely degrading eCPM and fill rates.

### The Solution: Keep Configuration

1. **Option 1: Declare standard IDs in `res/values/ids.xml`**
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <resources>
       <item name="ad_headline" type="id" />
       <item name="ad_body" type="id" />
       <item name="ad_call_to_action" type="id" />
       <item name="ad_app_icon" type="id" />
       <item name="ad_media" type="id" />
       <item name="ad_price" type="id" />
       <item name="ad_stars" type="id" />
       <item name="ad_store" type="id" />
       <item name="ad_advertiser" type="id" />
       <item name="ad_choices" type="id" />
   </resources>
   ```

2. **Option 2: Add `res/raw/keep.xml`**
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <resources xmlns:tools="http://schemas.android.com/tools"
       tools:keep="@id/ad_headline,@id/ad_body,@id/ad_call_to_action,@id/ad_app_icon,@id/ad_media,@id/ad_choices" />
   ```

3. **ProGuard Rules in `proguard-rules.pro`**:
   ```proguard
   # Keep Google Play Ads classes
   -keep class com.google.android.gms.ads.** { *; }
   -keep interface com.google.android.gms.ads.** { *; }

   # Keep Oz Ads SDK classes
   -keep class com.oz.android.** { *; }
   ```

---

## 3. Pangle Mediation (GMA Next-Gen, AAB & R8 / `shrinkResources`)

### Common Production Failure
In release AAB builds with `isMinifyEnabled = true` and `isShrinkResources = true` (especially when `namespace != applicationId`), Ad Inspector reports:
```text
Pangle US SDK — Failure
Adapter: Failed: Didn't initialize
SDK: Failed: resources not found, if you use aab please call PAGConfig.setPackageName
```

### Mandatory Checklist for Every App Integrating Pangle

1. **Pangle Maven repo** in `settings.gradle.kts`:
   ```kotlin
   maven { url = uri("https://artifact.bytedance.com/repository/pangle/") }
   ```

2. **Exclude legacy `play-services-ads`** in `app/build.gradle.kts` when using pure GMA Next-Gen (`ads-mobile-sdk`):
   ```kotlin
   configurations.configureEach {
       exclude(group = "com.google.android.gms", module = "play-services-ads")
       exclude(group = "com.google.android.gms", module = "play-services-ads-lite")
       exclude(group = "com.google.android.gms", module = "play-services-ads-api")
   }
   ```
   > Also ensure all native ad XML layouts use `<com.google.android.libraries.ads.mobile.sdk.nativead.MediaView>` (not `com.google.android.gms.ads.nativead.MediaView`), otherwise inflation will throw `ClassNotFoundException` once `play-services-ads` is excluded.

3. **Call `PAGConfig.setPackageName` and `PangleMediationAdapter.setPAConsent` in `Application.onCreate()`** (before `MobileAds.initialize`):
   ```kotlin
   PAGConfig.setPackageName(packageName)
   PangleMediationAdapter.setPAConsent(PAGConstant.PAGPAConsentType.PAG_PA_CONSENT_TYPE_CONSENT)
   ```

4. **Whitelist all `tt_*` resources in `app/src/main/res/raw/keep.xml`**:
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <resources xmlns:tools="http://schemas.android.com/tools"
       tools:keep="@layout/tt_*,@anim/tt_*,@drawable/tt_*,@string/tt_*,@color/tt_*,@dimen/tt_*,@integer/tt_*,@style/tt_*,@attr/tt_*,@raw/tt_*,@mipmap/tt_*,@id/tt_*,@menu/tt_*" />
   ```

5. **Add Pangle ProGuard / R8 rules in `app/proguard-rules.pro`**:
   ```proguard
   # Pangle SDK & AdMob Pangle Mediation Adapter (preserve classes and tt_* resources)
   -keep class com.bytedance.sdk.** { *; }
   -keep class com.pgl.ssdk.** { *; }
   -keep class com.google.ads.mediation.pangle.** { *; }
   -keepclassmembers class **.R$string { public static int tt_*; }
   -keepclassmembers class **.R$raw { public static int tt_*; }
   -keepclassmembers class **.R$drawable { public static int tt_*; }
   -keepclassmembers class **.R$mipmap { public static int tt_*; }
   -keepclassmembers class **.R$id { public static int tt_*; }
   -keepclassmembers class **.R$layout { public static int tt_*; }
   -keepclassmembers class **.R$menu { public static int tt_*; }
   -keepclassmembers class **.R$style { public static int tt_*; }
   -keepclassmembers class **.R$attr { public static int tt_*; }
   -keepclassmembers class **.R$dimen { public static int tt_*; }
   -keepclassmembers class **.R$color { public static int tt_*; }
   -keepclassmembers class **.R$anim { public static int tt_*; }
   -keepclassmembers class **.R$integer { public static int tt_*; }
   -dontwarn com.bytedance.sdk.**
   -dontwarn com.pgl.ssdk.**
   ```
