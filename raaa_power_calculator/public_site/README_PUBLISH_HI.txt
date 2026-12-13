RAAA POWER CALCULATOR — ONLINE PUBLISH & INSTALL GUIDE
Powered by Rounak Singh | PWA package v1.5

KYA MILEGA?
- Public HTTPS website link: logon ko link bhej sakte hain.
- Installable PWA: Android Chrome / desktop Chrome / Edge mein app ki tarah install.
- Service worker app shell ko cache karta hai, isliye pehli successful online visit ke baad app offline bhi khul sakta hai.
- App ke saved records abhi isi device/browser ke local storage mein rehte hain. Public hosting se records kisi shared server par upload nahi hote.

SABSE AASAN PUBLISH METHOD: NETLIFY DROP
1. Is ZIP ko computer par extract karein.
2. Extracted folder ke andar public_site folder kholein. Uske andar index.html, manifest.webmanifest, sw.js, icons/ aur netlify.toml hain.
3. Browser mein https://app.netlify.com/drop kholein.
4. public_site folder ko Netlify Drop par drag-and-drop karein.
5. Netlify ek public https://....netlify.app link dega. Ye link kisi ko bhi share kar sakte hain.
6. Apne phone par link kholkar app ko pehli baar online load hone dein.
7. Android Chrome: browser menu (⋮) > Install app / Add to Home screen.
   iPhone Safari: Share > Add to Home Screen.
   Desktop Chrome/Edge: address-bar install icon ya menu > Install RAAA Power Calculator.

UPDATE KAISE KAREIN?
1. Jab naya version mile, naya public_site folder use karein.
2. Netlify dashboard mein apni site kholein.
3. Updated public_site folder ko deploy area mein drop karein. Naya version publish ho jayega.
4. Service worker cache version badalne par purana app shell replace ho jayega.

ZAROORI DATA / PRIVACY NOTE
- Is version mein login, cloud database ya multi-user sync nahi hai.
- Har user ka data uske apne browser/device mein alag save hota hai.
- Aapke device ke historical records doosre users ko nahi dikhte; aur doosre users ke records aapko nahi dikhte.
- Browser data clear karne/uninstall karne se local records mit sakte hain. App ke CSV export ka backup rakhein.
- Agar aap chahte hain ki aap apne account se kisi bhi device par wahi records dekhein, ya team ke sab log common database use karein, to separate secure backend + login + database banana hoga. Power-plant operational data ko public database mein bina access control ke na rakhein.

APK NOTE
Ye package installable PWA hai, Android APK nahi. PWA ko website link se install kiya ja sakta hai. Standalone APK release ke liye Android Studio/SDK se alag build aur testing chahiye.

PUBLIC LINK NETLIFY PAR BANANE KE BAAD MILEGA. Is package mein koi fabricated/premade public URL nahi hai.


PRIVACY POLICY: privacy.html is included in this folder. After deployment, use the public HTTPS URL ending in /privacy.html in Google Play Console.
