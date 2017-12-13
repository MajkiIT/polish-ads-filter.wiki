# Spis  treści:
  * [**A) Yandex z uBlock Origin i AAK Cont**](#a-yandex-z-ublock-origin-i-aak-cont)
  * [**B) Yandex z uBlock Origin i Nano Defender**](#b-yandex-z-ublock-origin-i-nano-defender)
  * [**C) Yandex + Adguard Content Blocker (ACB nie obsługuje wszystkich reguł)**](#c-yandex--adguard-content-blocker-acb-nie-obs%C5%82uguje-wszystkich-regu%C5%82)


## A) Yandex z uBlock Origin i AAK Cont
<sup><sub>(lista porzucona na rzecz stworzenia rozszerzenia "Adblock Protector/Defender 2", więc z czasem będzie skuteczna jak ta od Reek)</sub></sup>

(wersja wideo - [www.youtube.com/watch?v=DgSkfzSb5BI](https://www.youtube.com/watch?v=DgSkfzSb5BI "https://www.youtube.com/watch?v=DgSkfzSb5BI"))

Yandex Browser pozwala na instalację rozszerzeń z Chrome i (Chr)Opery. Jednakże po tapnięciu zainstaluj, w przypadku blokerów/adblokerów, podaje, że ich nie supportuje.
Aby zainstalować uBlock Origin dla Yandexa, powinieneś wykonać parę kroków:

1. Po zainstalowaniu Yandex Browser możesz wejść w jego ustawienia (settings) i odznaczyć show Yandex Zen (Zen pokazuje newsy z różnych stron, wg. zainteresowań, historii, lokalizacji i innych czynników) i show ads above Tableau (to są oczywiście reklamy), następnie wejdź w notifications i odznacz show Tableau in the notifications bar (Tableau to widgety najczęściej odwiedzanych stron, w tym przypadku wyświetlane na pasku). Potem wróć do głównych ustawień i ustaw Shocking ad blocker na Disabled.
2. Potrzebny będzie eksplorator/menedżer plików. Jeśli nie masz żadnego, to polecam MiXplorer, którego pobierzesz z [xda-developers](https://forum.xda-developers.com/showthread.php?t=1523691 "https://forum.xda-developers.com/showthread.php?t=1523691") lub aplikacji XDA Labs. A spolszczenie do MiXplorer pobierzesz [stąd](http://www.mixplorer.com/language "http://www.mixplorer.com/language").
3. Pobierz **`uBlock0.chromium.zip`** z [github.com/gorhill/uBlock/releases](/gorhill/uBlock/releases "https://github.com/gorhill/uBlock/releases").
4. Po pobraniu włącz MiXplorer, wejdź do katalogu, w którym plik się pobrał, prawdopodobnie jest to Pamięć wewnętrzna/Download, odnajdź pobranego zipa, **dotknij** i **przytrzymaj go**, dotknij 3 kropki i wybierz — **wypakuj**.
5. **Utwórz nowy katalog** w dowolnym katalogu (dotknij + i katalog), wpisz jakąś nazwę, np. Rozszerzenia.
6. Wejdź do poprzednio utworzonego katalogu Rozszerzenia i dotknij na górze na ikonę listy i na wypakuj i wybierz, że chcesz wypakować do bieżącego katalogu i dotknij ok.
7. Wróć do Yandexa, wpisz do paska adresu - `chrome://extensions` i potwierdź Enterem.
8. Zaznacz **Developer mode**, dotknij **Load unpacked extension**, wybierz MiXplorer i wejdź do katalogu, w którym masz rozpakowane rozszerzenie (Pamięć wewnętrzna/Rozszerzenia/uBlock0.chromium) i wybierz **`manifest.json`**.
9. Dotknij **options** przy uBlocku lub 3 kropki, a potem **Extensions** i wybierz uBlock Origin oraz dotknij **zębatki**, by wejść w ustawienia uBlocka.
10. Wybierz filtry, jakie chcesz. A jeśli 2 polskie ci nie wystarczają, to wejdź na [certyficate.it/adblock](https://www.certyficate.it/adblock/) i subskrybuj dodatkowe.
11. Po włączeniu filtrów sprawdź, czy uBlock Origin działa. Wejdź np. na [wp.pl](https://wp.pl), jeśli tam nie ma reklam, to znaczy, że uBlock Origin działa. A jeśli są, to być może zrobiłeś coś nie tak, jak trzeba.
12. Gotowe!

Po poprawnym zainstalowaniu uBlocka nie będzie on automatycznie się aktualizował. Za każdym razem, jak pojawi się aktualizacja, należy to zrobić ręcznie zgodnie z instrukcją:
1. Usuń stary **`uBlock0.chromium.zip`**.
2. Pobierz nowy **`uBlock0.chromium.zip`** z [github.com/gorhill/uBlock/releases](/gorhill/uBlock/releases "https://github.com/gorhill/uBlock/releases").
3. **Wypakuj** nowy uBlock w te samo miejsce co stary — z **nadpisaniem** plików.
4. Włącz Yandex, następnie wpisz do paska adresu `chrome://extensions`, potwierdź Enterem i dotknij **Reload** pod uBlock Origin.
5. Gotowe!

Do tego zestawu warto jeszcze doinstalować Anti-Adblock Killer Continued, który zajmie się skryptami typu „wyłącz Adblocka, bo inaczej nie pozwolimy ci wejść na stronę". Aby to zrobić:
1. Do AAK Cont potrzebny będzie ci **Violentmonkey** (otwartoźródłowy) lub **Tampermonkey** (zamkniętoźródłowy), więc po uruchomieniu Yandexa wejdź na [chrome.google.com/webstore](https://chrome.google.com/webstore "https://chrome.google.com/webstore"), następnie wpisz to, co wolisz mieć i dotknij — dodaj do Chrome, a następnie — **add extension**.
2. Zainstaluj skrypt AAK Cont z:  
  [`xuhaiyang1234.gitlab.io/AAK-Cont/dist/aak-cont-script-ubo.user.js`](https://xuhaiyang1234.gitlab.io/AAK-Cont/dist/aak-cont-script-ubo.user.js "https://xuhaiyang1234.gitlab.io/AAK-Cont/dist/aak-cont-script-ubo.user.js").
3. Subskrybuj filtr AAK Cont z:  
  [`xuhaiyang1234.gitlab.io/AAK-Cont/index.html#filterlist`](https://xuhaiyang1234.gitlab.io/AAK-Cont/index.html#filterlist "https://xuhaiyang1234.gitlab.io/AAK-Cont/index.html#filterlist").
4. Włącz filtr **Adblock Warning Removal List** w uBlocku.
5. Sprawdź, czy działa. Wejdź na [antiblock.org/?p=v3&demo](http://antiblock.org/?p=v3&demo "http://antiblock.org/?p=v3&demo"). Jeśli wyświetli się komunikat „Please disable your ad blocker!", to znaczy, że być może zrobiłeś coś nie tak, jak trzeba, a jeśli nie, to gotowe!

## B) Yandex z uBlock Origin i Nano Defender
(wersja wideo (instalowanie) :arrow_right: [www.youtube.com/watch?v=nmEs0J4M-7I](https://www.youtube.com/watch?v=nmEs0J4M-7I "https://www.youtube.com/watch?v=nmEs0J4M-7I"))   
(wersja wideo (aktualizowanie) :arrow_right: [www.youtube.com/watch?v=k9t9PRDn5MU](https://www.youtube.com/watch?v=k9t9PRDn5MU "https://www.youtube.com/watch?v=k9t9PRDn5MU"))

Zamiast AAK Cont, można zainstalować Nano Defender, który lepiej sobie radzi z większością stron, na których są antyadblocki. Jednakże wadą tego rozwiązania jest to, iż Nano Defender często ma aktualizacje i niestety te aktualizacje trzeba robić ręcznie, za każdym razem powtarzając parę kroków. A więc zaczynamy:
1. Pobierz i zainstaluj **Extension source viewer** z [chrome.google.com/webstore/detail/chrome-extension-source-v/jifpbeccnghkjeaalbbjmodiffmgedin](https://chrome.google.com/webstore/detail/chrome-extension-source-v/jifpbeccnghkjeaalbbjmodiffmgedin "https://chrome.google.com/webstore/detail/chrome-extension-source-v/jifpbeccnghkjeaalbbjmodiffmgedin") (dotknij — **dodaj do Chrome**, a następnie — **add extension**).
2. Subskrybuj filtr Nano Defender z [jspenguin2017.github.io/uBlockProtector](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/").
3. Włącz filtr Adblock Warning Removal List w uBlocku.
4. Wejdź do panelu sterowania uBlocka, zaznacz **Jestem zaawansowanym użytkownikiem**, a następnie kliknij na zębatkę, która się pojawiła.
5. Zamień **unset** obok **userResourcesLocation** na 
   
   <a href="https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt">
   
   ```
   https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt
   ```
   
   </a>
6. Zasubskrybuj Nano filters i opcjonalnie Nano filters – Timer bypassing z [jspenguin2017.github.io/uBlockProtector](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/").
7. Wejdź na [chrome.google.com/webstore/detail/ublock-protector-extensio/ggolfgbegefeeoocgjbmkembbncoadlb](https://chrome.google.com/webstore/detail/ublock-protector-extensio/ggolfgbegefeeoocgjbmkembbncoadlb "https://chrome.google.com/webstore/detail/ublock-protector-extensio/ggolfgbegefeeoocgjbmkembbncoadlb").
8. Dotknij 3 kropek, wybierz **Extensions** :arrow_right: **Inspect contents of the current browser extension** :arrow_right: **Download as zip**.
9. Jeśli pisze „Download complete", to **uruchom menedżera plików** (np. MiXplorer), a następnie odnajdź pobrany zip (powinien być w katalogu Pamięć wewnętrzna/Download), **dotknij** i **przytrzymaj go**, dotknij 3 kropki i wybierz — **wypakuj**.
10. Wejdź do poprzednio utworzonego katalogu Rozszerzenia i dotknij na górze na ikonę listy i na wypakuj i wybierz, że chcesz wypakować do osobnego katalogu i dotknij ok.
11. Zmień nazwę nowo utworzonego katalogu na Nano_Defender (opcjonalnie).
12. Wejdź do katalogu Nano_Defender i usuń katalog _metadata.
13. Wróć do Yandexa, wpisz do paska adresu - `chrome://extensions` i potwierdź Enterem.
14. Zaznacz Developer mode, dotknij Load unpacked extension, wybierz Dokumenty/MiXplorer i wejdź do katalogu, w którym masz rozpakowane rozszerzenie (Pamięć wewnętrzna/Rozszerzenia/Nano_Defender) i wybierz manifest.json.
15. Sprawdź, czy działa. Wejdź na [antiblock.org/?p=v3&demo](http://antiblock.org/?p=v3&demo "http://antiblock.org/?p=v3&demo"). Jeśli wyświetli się komunikat _„Please disable your ad blocker!"_, to znaczy, że być może zrobiłeś coś nie tak, jak trzeba, a jeśli nie, to gotowe!

## C) Yandex + Adguard Content Blocker (ACB nie obsługuje wszystkich reguł)

1. Po zainstalowaniu Yandex Browser możesz wejść w jego **ustawienia** (settings) i **odznaczyć** `show Yandex Zen` (Zen pokazuje newsy z różnych stron, wg zainteresowań, historii, lokalizacji i innych czynników) i `show ads above Tableau` (to są oczywiście reklamy), następnie **wejdź w notifications** i **odznacz** `show Tableau in the notifications bar` (Tableau to widgety najczęściej odwiedzanych stron, w tym przypadku wyświetlane na pasku). Potem wróć do głównych ustawień i ustaw Shocking ad blocker na **Disabled**.
2. **Zainstaluj** Adguard Content Blocker z Google Play.
3. Wróć do Yandex, wejdź w jego **ustawienia** (settings), następnie tapnij na `Content blocker extensions` i wybierz Adguard Content Blocker.
4. **Uruchom** Adguard Content Blocker, następnie **wejdź** w filters i wybierz filtry, jakie chcesz. Jeśli nie ma tam filtrów, których szukasz, to tapnij 3 kreski, następnie user filter i import, a potem wpisz URL do filtru.
5. Sprawdź, czy działa, jeśli tak, to gotowe! A jeśli nie, to być może zrobiłeś coś nie tak, jak trzeba.