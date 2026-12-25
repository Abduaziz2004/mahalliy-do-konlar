# Mahalliy do'konlar

Mahalliy do'konlar uchun Android ilovaning asosi: Kotlin (Jetpack Compose) ilova ichiga Flutter moduli ulangan.

> **Holati: ishlanmoqda.** Hozircha faqat poydevor bor: Android ekranidagi tugma Flutter ekranini ochadi. Do'konlar ro'yxati, qidiruv va buyurtma hali yozilmagan.

## Tuzilishi

| Papka | Nima |
|---|---|
| `app/` | Android ilova: Kotlin, Jetpack Compose, Material 3 |
| `flutter_module/` | Flutter moduli: `lib/core` — rang va mavzu, `lib/features` — ekranlar |

`MainActivity` Flutter ekranini `FlutterActivity` orqali ochadi, modul esa `settings.gradle.kts` da ulanadi.

## Ishga tushirish

Kerak: Android Studio (Android SDK 37), JDK 17 yoki yangiroq va Flutter (Dart 3.14 yoki yangiroq). Ilova Android 7.0 va undan yuqorida ishlaydi.

```bash
git clone https://github.com/Abduaziz2004/mahalliy-do-konlar.git
cd mahalliy-do-konlar/flutter_module
flutter pub get          # Gradle uchun kerakli .android papkasini ham yaratadi
```

Keyin loyiha papkasini Android Studio'da ochib, **Run** ni bosing.
