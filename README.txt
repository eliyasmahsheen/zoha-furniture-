ZOHA FURNITURE  -  GitHub Pages + Mobile / Tablet App (PWA)
===================================================================

இந்த zip-ல் உள்ளவை
  index.html            - billing software (முழு app)
  manifest.webmanifest  - app பெயர், நிறம், icon விவரம்
  sw.js                 - offline வேலை செய்யும் service worker
  icons/                - app icons (உங்கள் ZOHA logo)
  .nojekyll             - GitHub Pages-க்கான கோப்பு (நீக்க வேண்டாம்)

--------------------------------------------------------------
பகுதி 1: GitHub Pages-ல் ஏற்றுவது (இலவசம்)
--------------------------------------------------------------
1. https://github.com -ல் உங்கள் கணக்கில் நுழையவும் (கணக்கு இல்லையெனில் Sign up).
2. மேலே வலப்பக்கம் "+"  ->  "New repository".
3. Repository name:  zoha-furniture   (எந்தப் பெயரும் ஆகும்)
   "Public" தேர்வு செய்து  "Create repository" அழுத்தவும்.
4. இந்த zip-ஐ உங்கள் computer-ல் Extract / Unzip செய்யவும்.
5. புதிய repository பக்கத்தில்  "uploading an existing file" என்ற இணைப்பை அழுத்தவும்.
6. Extract செய்த folder-க்குள் உள்ள  எல்லா கோப்புகளையும், "icons" folder-ஐயும்
   உள்ளே இழுத்துப் போடவும் (folder-ஐ அல்ல, உள்ளே இருப்பவற்றை).
   முக்கியம்: ".nojekyll" கோப்பு மறைந்திருக்கலாம் - அதையும் சேர்க்கவும்.
   (தெரியவில்லை என்றால்: Add file -> Create new file -> பெயர் ".nojekyll" -> Commit.)
7. கீழே "Commit changes" அழுத்தவும்.
8. அந்த repository-ல்  Settings -> Pages.
   "Build and deployment" -> Source: "Deploy from a branch".
   Branch: "main"  மற்றும் "/ (root)" -> Save.
9. 1-2 நிமிடம் காத்திருக்கவும். பிறகு Pages பக்கத்தில் உங்கள் முகவரி வரும்:
       https://உங்கள்-பயனர்பெயர்.github.io/zoha-furniture/
   இதுவே உங்கள் app முகவரி.

--------------------------------------------------------------
பகுதி 2: Phone / Tablet-ல் app ஆக install செய்வது
--------------------------------------------------------------
ANDROID (Chrome):
  1. மேலே உள்ள முகவரியை Chrome-ல் திறக்கவும்.
  2. App-ன் இடப்பக்க menu -> "Install App" அழுத்தவும்
     (அல்லது Chrome menu ⋮ -> "Install app" / "Add to Home screen").
  3. Home screen-ல் ZOHA Furniture icon வரும். அதைத் தொட்டால் தனி app போலத் திறக்கும்.

iPHONE / iPAD (Safari மட்டும்):
  1. முகவரியை Safari-ல் திறக்கவும் (Chrome-ல் அல்ல).
  2. Share பொத்தான் -> "Add to Home Screen" -> Add.

COMPUTER (Chrome / Edge):
  முகவரிப் பட்டையின் வலப்பக்கம் உள்ள "Install" ஐகானை அழுத்தவும்.

முதல் முறை internet-ல் திறந்த பிறகு, internet இல்லாமலும் bill போடலாம்.
(Excel import/export-க்கு மட்டும் முதல் முறை internet தேவை; பிறகு அதுவும் சேமிக்கப்படும்.)

--------------------------------------------------------------
முக்கியமான குறிப்புகள்
--------------------------------------------------------------
* DATA: உங்கள் bills, customers போன்ற data அந்தந்த phone / browser-ல் மட்டுமே சேமிக்கப்படும்.
  GitHub-ல் ஏறாது; ஒரு device-ல் போட்ட data மற்ற device-ல் தானாகத் தெரியாது.
  மாற்றுவதற்கு:  Tools -> Backup / Restore Data  (Backup எடுத்து, மற்ற device-ல் Restore).
  வாரம் ஒருமுறை Backup எடுக்கவும்.
* iPhone / iPad: Home screen app-ன் data, Safari-ல் திறந்ததன் data-வுடன் வேறானது.
  அதனால் Home screen-ல் சேர்த்த பிறகே company details, logo-வை அமைக்கவும்.
  (முன்பே Safari-ல் data போட்டிருந்தால் Backup எடுத்து app-ல் Restore செய்யவும்.)
* Public repository-ல் app code எல்லோருக்கும் தெரியும். index.html-ல் உள்ள
  இயல்புநிலை (default) முகவரியும் தெரியும். வேண்டாம் என்றால்
  Settings -> Company Details-ல் மாற்றி, index.html-ல் அந்த வரிகளை நீக்கவும்.
  (உங்கள் bills, customers data எந்தச் சூழலிலும் GitHub-ல் செல்லாது.)
* Password Lock: Settings -> Password Lock. இது சாதாரணப் பூட்டு மட்டுமே.

--------------------------------------------------------------
புதிய பதிப்பு ஏற்றுவது (Update)
--------------------------------------------------------------
1. புதிய index.html கிடைத்தால், GitHub repository-ல் பழையதை மாற்றவும்
   (Add file -> Upload files, அதே பெயர்).
2. sw.js-ஐத் திறந்து (பென்சில் ஐகான்) முதல் வரிக்குக் கீழ்:
       const V="zoha-app-v1";   ->   const V="zoha-app-v2";
   என எண்ணை மாற்றி Commit செய்யவும்.
3. Phone-ல் app-ஐ முழுவதும் மூடி, இரண்டு முறை திறந்தால் புதிய பதிப்பு வரும்.

--------------------------------------------------------------
Zoha Furniture போன்ற இன்னொரு நிறுவனத்துக்கு
--------------------------------------------------------------
தனி repository உருவாக்கி இதே கோப்புகளை ஏற்றவும்; பிறகு Settings -> Company Details-ல்
பெயர், முகவரி, logo மாற்றவும். ஒவ்வொரு repository-க்கும் தனி data இருக்கும்.
