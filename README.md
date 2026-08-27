# CareSpend Android app project

This is a native Android Studio project for CareSpend. It is a pilot/demo app using simulated money only.

## Build an APK
Open this folder in Android Studio, let Gradle sync, then choose:
Build > Build Bundle(s) / APK(s) > Build APK(s).

Android Studio will create the debug APK under:
app/build/outputs/apk/debug/

The official Android build system uses Gradle/Android Gradle Plugin to compile and package APKs. Release distribution requires signing; do not use the demo/debug build for production financial data.

## Demo
- Young Person App
- Manager Portal
- Simulated balance/savings
- Incentive progress
- Activity
- Manager payment demo
- Audit trail

## Not production
No real banking, card issuing, payment processing, child data, or safeguarding decisions are connected.
