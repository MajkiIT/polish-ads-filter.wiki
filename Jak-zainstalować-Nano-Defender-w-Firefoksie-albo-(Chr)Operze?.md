## **I. FIREFOX**

1. Zainstaluj **Nano defender** z [**addons.mozilla.org**/pl/firefox/addon/chrome-store-foxified/](https://addons.mozilla.org/pl/firefox/addon/real-nano-defender/ "https://addons.mozilla.org/pl/firefox/addon/real-nano-defender/") i uruchom ponownie Firefoksa.

2. Wejdź na [**chrome.google.com/webstore**/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb](https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb "https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb") i kliknij `add to Firefox`, a następnie `save unsigned addon to file`.

3. Jeśli używasz uBlock Origin wykonaj dodatkowe kroki:

   - aktywuj listę filtrów **Adblock Warning Removal List** w zakładce **Zewnętrzne filtry**

   - dodaj listę filtrów **Nano Defender Integration**:
      [`https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt
      `](https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt)

   - sprawdź czy masz aktywną opcje **Jestem zaawansowanym użytkownikiem** w zakładce **Ustawienia**. Następnie otwórz ustawienia tej opcji i zmień "unset" dla wpisu "userResourcesLocation" na `https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt`

      **jeśli już wykorzystujesz opcje User Resources musisz zmienić uBlock Origin na na Nano Adblocker lub ręcznie połączyć z uBlock Origin**

   - dodaj listę filtrów **Nano filters** (bazowy):
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt)

   - dodaj listę filtrów **Nano filters - Whitelist**
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt)

   - opcjonalnie dodaj listę filtrów Nano filters – Timer bypassing:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt)

      > Note: Nano Defender used to have some timer bypassing logic built in, but now, that will be handled by Nano Adblocker instead, you can install this functionality to uBlock Origin manually if you want.

<ul>

***

Dzięki niemu filmik odpala się na ➡️ [**wiadomosci.wp.pl**/tvp-info-przekracza-kolejne-granice-zobaczcie-jak-nazwali-kontrmanifestantow-6142973419370113a](https://wiadomosci.wp.pl/tvp-info-przekracza-kolejne-granice-zobaczcie-jak-nazwali-kontrmanifestantow-6142973419370113a "https://wiadomosci.wp.pl/tvp-info-przekracza-kolejne-granice-zobaczcie-jak-nazwali-kontrmanifestantow-6142973419370113a"), bez niego w ogóle nie rusza. 


Ta strona ➡️ [**blockadblock.com**](https://blockadblock.com/ "https://blockadblock.com/"), również działa prawidłowo, nie wykrywa uBlocka.

Tutaj też nie wykrywa uBlocka ➡️ [**zrabatowani.pl**](https://zrabatowani.pl "https://zrabatowani.pl").

</ul>


Zaleta tego jest taka, że jeśli jakaś strona nie działała z AAK Cont, a dali aktualizację. żeby działało na Nano Defenderze, to można go zainstalować i nie czekać na aktualizację AAK Cont.

**UWAGA!!!!** Jednakże INSTALACJA, jak i UŻYWANIE Nano Defender na Waterfoxie/Firefoksie JEST NA WŁASNE RYZYKO, gdyż mimo wszystko mogą wystąpić pewne błędy oraz niechciane wykonania kodu, itd.
> - Firefox will inject content script to all opened tabs when the extension starts, this can cause it to malfunction, and could, in some case, allow unwanted code execution.
> - `a.inject` and `a.injectWithRuntime`, as well as every function that depends on them, will trip on Firefox CSP. The standard says extensions are excluded from CSP, so this is a bug in Firefox, but they seems to be not fixing it. 
> - Firefox does not allow redirecting to data URL for XMLHttpRequest, which breaks some of author's solutions.

## II. <sub><sup>(CHR)</sup></sub>OPERA
(wersja wideo - [www.youtube.com/watch?v=R5iB1-6B1A0](https://www.youtube.com/watch?v=R5iB1-6B1A0 "https://www.youtube.com/watch?v=R5iB1-6B1A0"))

1. Zainstaluj **Extension Source Viewer** z [**addons.opera.com**/pl/extensions/details/extension-source-viewer/?display=en](https://addons.opera.com/pl/extensions/details/extension-source-viewer/?display=en "https://addons.opera.com/pl/extensions/details/extension-source-viewer/?display=en").
2. Wejdź na [**chrome.google.com/webstore**/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb](https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb "https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb") i kliknij na pasku adresu na ikonkę **CRX**, a następnie kliknij na `install`.
3. Wejdź na `opera://extensions`, a następnie kliknij zainstaluj przy **Nano Defender**, potwierdź jeszcze raz naciskając zainstaluj i ciesz się z działającego **Nano Defendera**!

<details><summary>Alternatywna metoda z użyciem <code>Download Chrome Extension</code>:</summary><br>

1. Zainstaluj Download Chrome Extension z [**addons.opera.com**/pl/extensions/details/download-chrome-extension-9/?display=en](https://addons.opera.com/pl/extensions/details/download-chrome-extension-9/?display=en "https://addons.opera.com/pl/extensions/details/download-chrome-extension-9/?display=en").
2. Wejdź na [**chrome.google.com/webstore**/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb](https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb "https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb") i kliknij `Dodaj do Opera`.
3. Wejdź na `opera://extensions`, a następnie kliknij zainstaluj przy **Nano Defender**, potwierdź jeszcze raz naciskając zainstaluj i ciesz się z działającego **Nano Defendera**!

</details>
<br>


**UWAGA!!!!** Nie gwarantuję, że Nano Defender będzie w pełni działał na Operze, gdyż nie obsługuje ona pewnych API, które Chrome obsługuje, więc może się zdarzyć, że coś nie będzie działać i niestety ze strony autora rozszerzenia nie ma wsparcia dla użytkowników Opery.