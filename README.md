# Mobile Application Development Lab – Srijit

| # | Date | Experiment | Folder |
|---|------|------------|--------|
| 1 | 01-09-24 | Designing a Visiting Card | `Exp1_VisitingCard` |
| 2 | 08-09-24 | Designing a Calculator Android App | `Exp2_Calculator` |
| 3 | | Designing an application to implement a counter using Multithreading and Handler | `Exp3_Counter_Multithreading` |
| 4 | | Designing a Wallpaper (changer) app | `Exp4_Wallpaper` |
| 5 | | Implement User Registration (Signup → Login → Welcome) | `Exp5_UserRegistration` |

## How to run any experiment (Android Studio)
1. New Project → **Empty Views Activity** → Language: **Java**.
2. Use the package name written at the top of the `.java` file (e.g. `com.example.calculator`).
3. Copy the `.java` files into `app/src/main/java/<package>/`.
4. Copy the layout `.xml` files into `app/src/main/res/layout/`.
5. Extra files:
   - Exp 1: `card_bg.xml` → `res/drawable/`
   - Exp 4: `drawable/one.png … five.png` → `res/drawable/`, and add the `SET_WALLPAPER` permission from `AndroidManifest.xml`
   - Exp 5: replace `AndroidManifest.xml` activities so `Signup` is the launcher and `Signin`, `Welcome` are registered
6. Run on emulator / phone.
