# Soko la Biashara: maelekezo ya kuweka mtandaoni

Matokeo: website ya kudumu (mf. `jina-lako.web.app`) inayofunguka kwenye Chrome kwa kila mtu, bila akaunti ya Claude. Watu wanaweza kuiweka kwenye simu ("Weka kwenye simu").

## 1. Firebase (bure kuanzia, angalia masharti ya sasa kwenye firebase.google.com/pricing)
1. Ingia https://console.firebase.google.com kwa Gmail yako, bonyeza **Create a project**, weka jina.
2. **Build > Firestore Database > Create database**. Chagua "production mode" na eneo lililo karibu.
3. **Build > Authentication > Get started > Sign-in method > Google > Enable**.
4. **Project settings (gia juu kushoto) > Your apps > ikoni ya `</>` (Web)**. Sajili app, kisha nakili `firebaseConfig`.

## 2. Weka mipangilio kwenye faili
1. Fungua `index.html`. Badilisha `WEKA_HAPA` zote kwa thamani ulizonakili, na `ADMIN_EMAIL_HAPA` kwa Gmail yako (ya kuidhinisha matangazo).
2. Fungua `firestore.rules`. Badilisha `ADMIN_EMAIL_HAPA` kwa Gmail ile ile.

## 3. Weka mtandaoni (kwenye kompyuta)
1. Sakinisha Node.js (nodejs.org).
2. Kwenye folda hii fungua terminal:
```
npm install -g firebase-tools
firebase login
firebase use --add        (chagua project yako)
firebase deploy
```
3. Mwishoni utapewa link ya aina `https://PROJECT-ID.web.app`. Hiyo ndiyo link ya kutuma kwa kila mtu.

## 4. Jaribu
- Fungua link kwenye Chrome, ingia na Gmail ya msimamizi, tuma tangazo la mfano, kisha liidhinishe kwenye sehemu ya "Maombi yanayosubiri".
- Ukiona ujumbe wa "permission denied", angalia kuwa barua pepe kwenye `firestore.rules` na `index.html` ni zile zile na umefanya `firebase deploy` tena.

## Malipo
Wafanyabiashara wanalipa TSh 5,000 kwa kila tangazo kupitia HaloPesa kwenda 0614727563, wanaweka namba ya muamala, nawe unaidhinisha baada ya kuona ujumbe wa pesa. Kuthibitisha ni kwa mkono, hakuna malipo ya kiotomatiki.

## Baadaye: Play Store
Website hii ikishafanya kazi, inaweza kufungwa kuwa app ya Play Store kwa PWABuilder (pwabuilder.com). Masharti ya akaunti ya Play yanabaki yale tuliyozungumza (ada ya $25 na wajaribu 12 kwa siku 14 kwa akaunti mpya ya kibinafsi).
