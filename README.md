# Pakistan Economic Indicators Dashboard

Pakistan ke main economic indicators ka ek interactive dashboard: CPI inflation, SBP policy rate, GDP growth, rupee exchange rate, foreign exchange reserves, workers' remittances, current account aur KSE-100.

Data 11 December 2026 tak ka hai. Sources `index.html` ke neeche "Sources and notes" section mein diye gaye hain (PBS, State Bank of Pakistan, Business Recorder, Dawn, Express Tribune).

## Files

- `index.html`: poora website (HTML, CSS aur JavaScript ek hi file mein). Koi library ya build step nahi chahiye.
- `README.md`: yeh file.

## Computer par chalane ka tareeqa

`index.html` par double click karein. Woh browser mein khul jayegi. Fonts ke liye internet chahiye, warna system fonts use honge.

## GitHub par upload karna

1. github.com par login karein.
2. Upar right mein **+** par click karein, phir **New repository** chunein.
3. Repository ka naam likhein, maslan `pakistan-economic-dashboard`. **Public** rakhein aur **Create repository** dabayein.
4. Naye page par **uploading an existing file** link par click karein.
5. Zip ko extract karein, phir `index.html` aur `README.md` ko browser mein drag and drop karein.
6. Neeche **Commit changes** dabayein.

## Free website banana (GitHub Pages)

1. Repository mein **Settings** kholen.
2. Left menu mein **Pages** chunein.
3. **Source** mein **Deploy from a branch** rakhein. Branch **main** aur folder **/ (root)** chunein, phir **Save** dabayein.
4. 1 se 2 minute baad aap ki website yahan chalegi: `https://<aapka-username>.github.io/pakistan-economic-dashboard/`

## Data update karna

Numbers `index.html` ke neeche `<script>` section mein hain. `CPI`, `POL` (policy rate) aur `REM` (remittances) ki arrays mein nayi values add karein, aur `MON` mein mahine ka naam. Baqi charts ka data usi script mein neeche diya hai.
