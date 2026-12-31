JARVIS AI Android APK - Mobile se build karne ka tarika

1) GitHub app ya browser mein github.com kholo aur login karo.
2) + button > New repository. Naam: JARVIS-Android. Public ya Private choose karke Create repository.
3) Is ZIP ko extract karo. GitHub repository mein Add file > Upload files se ZIP ke andar ke saare files/folders upload karo (ZIP file ko as-is upload mat karna). Commit changes dabao.
4) Repository ke Actions tab mein jao. Agar GitHub Actions enable karne ko kahe to enable karo.
5) "Build JARVIS APK" workflow kholo > Run workflow dabao. Agar workflow pehle se start ho gaya ho to us run ko kholo.
6) Build complete hone par run page ke Artifacts section mein JARVIS-AI-APK download karo.
7) ZIP download karke Android phone par extract karo. app-debug.apk ko tap karke install karo. Android unknown-app install permission maang sakta hai; sirf apne banaye hue APK ke liye allow karo.
8) App kholo > top-right ⚙ > Gemini API key paste > Save. Mic permission allow karo.

Gemini key: https://aistudio.google.com/apikey
API key ko GitHub repo mein kabhi mat daalna. App ke Settings mein hi enter karo.
API use par Google ke usage limits/charges apply ho sakte hain.
Voice recognition ke liye phone par speech service / Google app configured hona aur internet hona zaroori ho sakta hai.

NOTE: Yeh starter Android app hai. API key app ke private preferences mein save hoti hai, lekin advanced security ke liye production app mein server-side proxy behtar hota hai. APK debug-signed hai, personal testing ke liye. Play Store publishing ke liye release signing alag se karni hogi.
