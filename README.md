# पोल्ट्री फार्म Pro - Android APK Build Guide

या ZIP मध्ये तुमच्या ऑफलाइन अ‍ॅपचा संपूर्ण Android WebView प्रोजेक्ट तयार आहे.

## GitHub वरून APK कसे बनवायचे?
1. GitHub वर नवीन Repository तयार करा (उदा. `poultry-farm-pro`).
2. या ZIP मधील सर्व फाइल्स अनझिप करून त्या Repository मध्ये अपलोड करा (`.github/workflows/build-apk.yml` ही फाइल आत राहील याची खात्री करा).
3. GitHub वर वरच्या **Actions** टॅबमध्ये जा -> **Build Android APK** वर क्लिक करा.
4. बिल्ड हिरवा (Success) झाल्यावर खाली **Artifacts** मधून **`PoultryFarmPro-APK`** डाउनलोड करा आणि त्यातील `.apk` फाइल फोनवर इन्स्टॉल करा.
