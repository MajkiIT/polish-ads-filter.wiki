tutorial possible thanks to @hawkeye116477
===========================================================================================
@MajkiIT A może tutorial jak zainstalować uBlock Protector Extension na Firefoksie?

1. Zainstaluj Chrome Store Foxified z https://addons.mozilla.org/pl/firefox/addon/chrome-store-foxified/ i uruchom ponownie Firefoxa.
2. Wejdź w about:config, znajdź xpinstall.signatures.required i ustaw na false.
3. Wejdź na https://chrome.google.com/webstore/detail/ublock-protector-extensio/ggolfgbegefeeoocgjbmkembbncoadlb i kliknij add to Firefox, a następnie save unsigned addon to file.
4. Przeciągnij zapisany plik xpi na pasek adresu i zgódź się na instalację.
5. Uruchom ponownie Firefoksa i ciesz się z działającego uBlock Protector Extension. Tylko pamiętaj, że twórca rozszerzenia nie udziela wsparcia dla Firefoksa.

Działa to poprawnie, dzięki niemu filmik odpala się na https://wiadomosci.wp.pl/tvp-info-przekracza-kolejne-granice-zobaczcie-jak-nazwali-kontrmanifestantow-6142973419370113a, bez niego w ogóle nie rusza. Ta strona --> https://blockadblock.com/ , również działa prawidłowo, nie wykrywa uBlocka. Tutaj też nie wykrywa uBlocka --> https://zrabatowani.pl/.

Tylko tego rozwiązania wada jest taka, że jak wyjdzie update, to trzeba będzie pewnie te kroki powtórzyć. Można też te rozszerzenie wysłać do AMO, wtedy zostanie podpisane i będzie można pominąć krok 2, ale do tego trzeba mieć oczywiście konto developera na AMO.
Zaleta tego jest taka, że jak jakaś strona nie działała z AAK Cont, a dali aktualizację. żeby działało na Protectorze, to można go zainstalować i nie czekać na aktualizację AAK Cont.