# Spis  treści:
  * [**A) Yandex + Nano Adblocker + Nano Defender**](#a-yandex--nano-adblocker--nano-defender)
  * [**B) Yandex + uBlock Origin + Nano Defender**](#b-yandex--ublock-origin--nano-defender)
  * [**C) Yandex + AdGuard Content Blocker (ACB nie obsługuje wszystkich reguł)**](#c-yandex--adguard-content-blocker-acb-nie-obs%C5%82uguje-wszystkich-regu%C5%82)


## A) Yandex + Nano Adblocker + Nano Defender
(wersja wideo - już wkrótce)

Aby zainstalować Nano Adblocker dla Yandexa, powinieneś wykonać parę kroków:

1. Po zainstalowaniu Yandex Browser możesz wejść w jego ustawienia (settings) i odznaczyć show Yandex Zen (Zen pokazuje newsy z różnych stron, wg. zainteresowań, historii, lokalizacji i innych czynników) i show ads above Tableau (to są oczywiście reklamy), następnie wejdź w notifications i odznacz show Tableau in the notifications bar (Tableau to widgety najczęściej odwiedzanych stron, w tym przypadku wyświetlane na pasku). Potem wróć do głównych ustawień i ustaw Shocking ad blocker na Disabled.
2. Pobierz i zainstaluj [Nano Adblocker](https://chrome.google.com/webstore/detail/nano-adblocker/gabbbocakeomblphkmmnoamkioajlkfo) (dotknij **DODAJ DO CHROME**)
3. Wybierz filtry, jakie chcesz. A jeśli 2 polskie ci nie wystarczają, to wejdź na [certyficate.it/adblock](https://www.certyficate.it/adblock/) i zasubskrybuj dodatkowe.
4. Gotowe!

Do tego zestawu warto jeszcze doinstalować Nano Defender, który zajmie się skryptami typu „wyłącz Adblocka, bo inaczej nie pozwolimy ci wejść na stronę". Aby to zrobić:
1. Potrzebny będzie ci eksplorator/menedżer plików. Jeśli nie masz żadnego, to polecam MiXplorer, którego pobierzesz z [xda-developers](https://forum.xda-developers.com/showthread.php?t=1523691 "https://forum.xda-developers.com/showthread.php?t=1523691") lub aplikacji XDA Labs. A spolszczenie do MiXplorer pobierzesz [stąd](http://www.mixplorer.com/language "http://www.mixplorer.com/language").
2. Wejdź na [robwu.nl/crxviewer](https://robwu.nl/crxviewer/), a następnie w polu, gdzie pisze **Enter the URL of Chrome extension**, wklej `https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb`, potem dotknij **Open in this viewer**, **Download** i **OK**
3. Jeśli pisze „Download complete", to **uruchom menedżera plików** (np. MiXplorer), a następnie odnajdź pobrany zip (powinien być w katalogu Pamięć wewnętrzna/Download), **dotknij** i **przytrzymaj go**, dotknij 3 kropki i wybierz — **wypakuj**.
4. Wejdź do poprzednio utworzonego katalogu Rozszerzenia i dotknij na górze na ikonę listy i na wypakuj i wybierz, że chcesz wypakować do osobnego katalogu i dotknij ok.
5. Zmień nazwę nowo utworzonego katalogu na Nano_Defender (opcjonalnie).
6. Wejdź do katalogu Nano_Defender i usuń katalog _metadata.
7. Wróć do Yandexa, wpisz do paska adresu - `chrome://extensions` i potwierdź Enterem.
8. Zaznacz Developer mode, dotknij Load unpacked extension, wybierz Dokumenty/MiXplorer i wejdź do katalogu, w którym masz rozpakowane rozszerzenie (Pamięć wewnętrzna/Rozszerzenia/Nano_Defender) i wybierz manifest.json.
9. Sprawdź, czy działa. Wejdź na [antiblock.org/?p=v3&demo](http://antiblock.org/?p=v3&demo "http://antiblock.org/?p=v3&demo"). Jeśli wyświetli się komunikat _„Please disable your ad blocker!"_, to znaczy, że być może zrobiłeś coś nie tak, jak trzeba, a jeśli nie, to gotowe!

**_UWAGA!!! Aktualizacje Nano Defendera niestety trzeba wykonywać ręcznie, ponieważ sam się nie zaktualizuje, a więc za każdym razem trzeba go pobierać i nadpisywać pliki._**

## B) Yandex + uBlock Origin + Nano Defender
(wersja wideo (instalowanie) :arrow_right: [www.youtube.com/watch?v=nmEs0J4M-7I](https://www.youtube.com/watch?v=nmEs0J4M-7I "https://www.youtube.com/watch?v=nmEs0J4M-7I"))   
(wersja wideo (aktualizowanie) :arrow_right: [www.youtube.com/watch?v=k9t9PRDn5MU](https://www.youtube.com/watch?v=k9t9PRDn5MU "https://www.youtube.com/watch?v=k9t9PRDn5MU"))

Do tego zestawu warto jeszcze doinstalować Nano Defender, który zajmie się skryptami typu „wyłącz Adblocka, bo inaczej nie pozwolimy ci wejść na stronę". Aby to zrobić:

1. Potrzebny będzie ci eksplorator/menedżer plików. Jeśli nie masz żadnego, to polecam MiXplorer, którego pobierzesz z [xda-developers](https://forum.xda-developers.com/showthread.php?t=1523691 "https://forum.xda-developers.com/showthread.php?t=1523691") lub aplikacji XDA Labs. A spolszczenie do MiXplorer pobierzesz [stąd](http://www.mixplorer.com/language "http://www.mixplorer.com/language").
2. Wejdź na [robwu.nl/crxviewer](https://robwu.nl/crxviewer/), a następnie w polu, gdzie pisze **Enter the URL of Chrome extension**, wklej `https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb`, potem dotknij **Open in this viewer**, **Download** i **OK**.
3. Jeśli pisze „Download complete", to **uruchom menedżera plików** (np. MiXplorer), a następnie odnajdź pobrany zip (powinien być w katalogu Pamięć wewnętrzna/Download), **dotknij** i **przytrzymaj go**, dotknij 3 kropki i wybierz — **wypakuj**.
4. Wejdź do poprzednio utworzonego katalogu Rozszerzenia i dotknij na górze na ikonę listy i na wypakuj i wybierz, że chcesz wypakować do osobnego katalogu i dotknij ok.
5. Zmień nazwę nowo utworzonego katalogu na Nano_Defender (opcjonalnie).
6. Wejdź do katalogu Nano_Defender i usuń katalog _metadata.
7. Wróć do Yandexa, wpisz do paska adresu - `chrome://extensions` i potwierdź Enterem.
8. Zaznacz Developer mode, dotknij Load unpacked extension, wybierz Dokumenty/MiXplorer i wejdź do katalogu, w którym masz rozpakowane rozszerzenie (Pamięć wewnętrzna/Rozszerzenia/Nano_Defender) i wybierz manifest.json.
9. Włącz filtr Adblock Warning Removal List w uBlocku.
10. Subskrybuj filtr Nano Defender Integration z [jspenguin2017.github.io/uBlockProtector](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/").
11. Wejdź do panelu sterowania uBlocka, zaznacz **Jestem zaawansowanym użytkownikiem**, a następnie dotknij zębatkę, która się pojawiła.
12. Zamień **unset** obok **userResourcesLocation** na  
   [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt).
wewnętrzna/Rozszerzenia/Nano_Defender) i wybierz manifest.json.
13. Sprawdź, czy działa. Wejdź na [antiblock.org/?p=v3&demo](http://antiblock.org/?p=v3&demo "http://antiblock.org/?p=v3&demo"). Jeśli wyświetli się komunikat _„Please disable your ad blocker!"_, to znaczy, że być może zrobiłeś coś nie tak, jak trzeba, a jeśli nie, to gotowe!

**_UWAGA!!! Aktualizacje Nano Defendera niestety trzeba wykonywać ręcznie, ponieważ sam się nie zaktualizuje, a więc za każdym razem trzeba go pobierać i nadpisywać pliki._**

## C) Yandex + AdGuard Content Blocker (ACB nie obsługuje wszystkich reguł)

1. Po zainstalowaniu Yandex Browser możesz wejść w jego **ustawienia** (settings) i **odznaczyć** `show Yandex Zen` (Zen pokazuje newsy z różnych stron, wg zainteresowań, historii, lokalizacji i innych czynników) i `show ads above Tableau` (to są oczywiście reklamy), następnie **wejdź w notifications** i **odznacz** `show Tableau in the notifications bar` (Tableau to widgety najczęściej odwiedzanych stron, w tym przypadku wyświetlane na pasku). Potem wróć do głównych ustawień i ustaw Shocking ad blocker na **Disabled**.
2. **Zainstaluj** AdGuard Content Blocker z Google Play.
3. Wróć do Yandex, wejdź w jego **ustawienia** (settings), następnie tapnij na `Content blocker extensions` i wybierz Adguard Content Blocker.
4. **Uruchom** AdGuard Content Blocker, następnie **wejdź** w filters i wybierz filtry, jakie chcesz. Jeśli nie ma tam filtrów, których szukasz, to tapnij 3 kreski, następnie user filter i import, a potem wpisz URL do filtru.
5. Sprawdź, czy działa, jeśli tak, to gotowe! A jeśli nie, to być może zrobiłeś coś nie tak, jak trzeba.