**I. FIREFOX/WATERFOX**
1. Zainstaluj Chrome Store Foxified z https://addons.mozilla.org/pl/firefox/addon/chrome-store-foxified/ i uruchom ponownie Firefoksa/Waterfoksa.
2. Wejdź w about:config, znajdź xpinstall.signatures.required i ustaw na false.
3. Wejdź na https://chrome.google.com/webstore/detail/ublock-protector-extensio/ggolfgbegefeeoocgjbmkembbncoadlb i kliknij add to Firefox, a następnie save unsigned addon to file.
4. Przeciągnij zapisany plik xpi na pasek adresu i zgódź się na instalację.
5. Uruchom ponownie Firefoksa/Waterfoksa i ciesz się z działającego uBlock Protector Extension. Tylko pamiętaj, że twórca rozszerzenia nie udziela wsparcia dla tych przeglądarek internetowych.

Dzięki niemu filmik odpala się na https://wiadomosci.wp.pl/tvp-info-przekracza-kolejne-granice-zobaczcie-jak-nazwali-kontrmanifestantow-6142973419370113a, bez niego w ogóle nie rusza. Ta strona --> https://blockadblock.com/ , również działa prawidłowo, nie wykrywa uBlocka. Tutaj też nie wykrywa uBlocka --> https://zrabatowani.pl/.

Tylko tego rozwiązania wada jest taka, że jak wyjdzie update, to trzeba będzie pewnie te kroki powtórzyć. Można też te rozszerzenie wysłać do AMO, wtedy zostanie podpisane i będzie można pominąć krok 2, ale do tego trzeba mieć oczywiście konto developera na AMO.
Zaleta tego jest taka, że jak jakaś strona nie działała z AAK Cont, a dali aktualizację. żeby działało na Protectorze, to można go zainstalować i nie czekać na aktualizację AAK Cont.

**UWAGA!!!!** Jednakże INSTALACJA, jak i UŻYWANIE uBlock Protector Extension na Firefoxie/Waterfoxie JEST NA WŁASNE RYZYKO, gdyż mimo wszystko mogą wystąpić pewne błędy oraz niechciane wykonania kodu, itd.
> - Firefox will inject content script to all opened tabs when the extension starts, this can cause it to malfunction, and could, in some case, allow unwanted code execution.
> - `a.inject` and `a.injectWithRuntime`, as well as every function that depends on them, will trip on Firefox CSP. The standard says extensions are excluded from CSP, so this is a bug in Firefox, but they seems to be not fixing it. 
> - Firefox does not allow redirecting to data URL for XMLHttpRequest, which breaks some of author's solutions.

**II. (CHR)OPERA** (wersja video - https://www.youtube.com/watch?v=R5iB1-6B1A0)
1. Zainstaluj Extension Source Viewer z https://addons.opera.com/pl/extensions/details/extension-source-viewer/?display=en.
2. Wejdź na https://chrome.google.com/webstore/detail/ublock-protector-extensio/ggolfgbegefeeoocgjbmkembbncoadlb i kliknij na pasku adresu na ikonkę CRX, a następnie kliknij na install.
3. Wejdź na `opera://extensions`, a następnie kliknij zainstaluj przy uBlock Protector Extension, potwierdź jeszcze raz naciskając zainstaluj i ciesz się z działającego Protectora!

**UWAGA!!!!** Nie gwarantuję, że uBlock Protector Extension będzie w pełni działał na Operze, gdyż nie obsługuje ona pewnych API, które Chrome obsługuje, więc może się zdarzyć, że coś nie będzie działać i niestety ze strony autora rozszerzenia nie ma wsparcia dla użytkowników Opery.