RAAA POWER CALCULATOR — GOOGLE PLAY STORE PAR TAIYARI

1) Android Studio Meerkat ya naya version install karein.
2) Android SDK Platform 36 aur Build Tools install karein. JDK 17 select karein.
3) Is ZIP ke android folder ko Android Studio mein open karke Gradle sync karein.
4) Build > Generate Signed Bundle / APK > Android App Bundle chunein. Apna upload keystore banayein aur password/backup surakshit rakhein.
5) Google Play Console par developer account banayein: https://play.google.com/console/signup . Fee ek baar US$25 hai; identity verification bhi hoti hai.
6) Play Console mein app create karein, AAB upload karein, store listing, screenshots, contact email, privacy policy URL aur App content/Data safety sections complete karein.
7) Naye personal developer accounts (13 Nov 2023 ke baad) ko production access se pehle 12 testers ke saath 14 din continuous closed test karna hota hai.

IMPORTANT: Is package mein signed AAB nahi hai. Is environment mein Android SDK nahi tha, isliye source ko compile/sign nahi kiya gaya.

Privacy policy: public_site/privacy.html ko HTTPS par host karein. Netlify Drop par public_site folder upload karke generated link ke aakhir mein /privacy.html Play Console mein dein.

Current app data har user ke apne device par local save hota hai. Shared cloud/database ya multi-device sync nahi hai.

Current applicationId/package: com.raaapower.calculator — Play Console mein create karne se pehle package name confirm karein; baad mein change nahi hota.
