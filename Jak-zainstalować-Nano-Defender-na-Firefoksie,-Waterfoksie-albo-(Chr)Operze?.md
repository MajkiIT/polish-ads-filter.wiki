## Spis treści

<ol type="I"> 
<li><p><a href="#i-firefox-quantum-57">FIREFOX QUANTUM (57+)</a></p></li>
<li><p><a href="#ii-waterfox">WATERFOX</a></p></li>
<li><p><a href="#iii-chropera"><sub><sup>(CHR)</sup></sub>OPERA</a></p></li>
</ol>




## **I. FIREFOX QUANTUM (57+)**

1. Zainstaluj [**Nano Defender**](https://addons.mozilla.org/pl/firefox/addon/real-nano-defender/ "https://addons.mozilla.org/pl/firefox/addon/real-nano-defender/") i uruchom ponownie Firefoksa.

2. Jeśli używasz [Nano Adblockera](https://addons.mozilla.org/pl/firefox/addon/real-nano-adblocker/ "https://addons.mozilla.org/pl/firefox/addon/real-nano-adblocker/") lista filtrów **Nano Defender Integration** powinna się automatycznie po chwili aktywować.

3. Jeśli używasz uBlocka Origin wykonaj dodatkowe kroki:

     (Strona pozwalająca na szybką subskrypcje filtrów: [jspenguin2017.github.io/uBlockProtector/](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/")):


    <ol><details><summary>Spolszczona lista kroków (kliknij aby rozwinąć / zwinąć)</summary>

   - Włącz listę filtrów **Adblock Warning Removal List** w zakładce **Zewnętrzne filtry**

   - Dodaj listę filtrów **Nano Defender Integration**:
      [`https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt
      `](https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt)

    - Wejdź do panelu sterowania uBlocka, zaznacz **Jestem zaawansowanym użytkownikiem** w karcie **Ustawienia**. Następnie kliknij na zębatkę, która się pojawiła obok tej opcji i zmień wartość "`unset`" dla wpisu "`userResourcesLocation`" na: `https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt`

      **Uwaga: Jeśli już wykorzystujesz opcję User Resources, to zamień uBlock Origin na Nano Adblocker lub ręcznie połącz (scal) zasoby z uBlock Origin**

   - Dodaj listę filtrów **Nano filters**:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt)

   - Dodaj listę filtrów **Nano filters - Whitelist**
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt)

   - (Opcjonalnie) dodaj listę filtrów Nano filters – Timer bypassing:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt)

      > Uwaga: Nano Defender miał wbudowaną pewną logikę Pomijania odliczania czasu, ale teraz to jest obsługiwane przez Nano Adblocker, możesz ręcznie zainstalować tą funkcjonalność do uBlocka Origin jeśli chcesz.
     </details></ol>

4. Ciesz się z działającego **Nano Defendera**!     


## **II. WATERFOX**

<ul>

1. Zainstaluj rozszerzenie [**Disable Add-on Compatibility Checks**](https://addons.mozilla.org/pl/firefox/addon/checkcompatibility/ "https://addons.mozilla.org/pl/firefox/addon/checkcompatibility/"), kliknij **Dodaj do Firefoksa**, a następnie **Dodaj**.

2. Wpisz w pasek adresu `about:config`,
   - następnie kliknij prawym przyciskiem myszy **Dodaj ustawienie typu -> Łańcuch (string)**, potem wpisz:
      ```
      general.useragent.override.addons.mozilla.org
      ```

   - kliknij **ok**, a następnie wpisz:  
      ```
      Mozilla/5.0 (Windows NT 10.0; rv:57.0) Gecko/20100101 Firefox/57.0
      ```  
      i kliknij **ok**.

3. Zainstaluj [**Nano Defender**](https://addons.mozilla.org/pl/firefox/addon/real-nano-defender/ "https://addons.mozilla.org/pl/firefox/addon/real-nano-defender/"), kliknij **Dodaj do Firefoksa**,  a następnie **Dodaj**.

4. Jeśli używasz [Nano Adblockera](https://addons.mozilla.org/pl/firefox/addon/real-nano-adblocker/ "https://addons.mozilla.org/pl/firefox/addon/real-nano-adblocker/") lista filtrów **Nano Defender Integration** powinna się automatycznie po chwili aktywować.

5. Jeśli używasz uBlocka Origin wykonaj dodatkowe kroki:

     (Strona pozwalająca na szybką subskrypcje filtrów: [jspenguin2017.github.io/uBlockProtector/](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/")):


    <ol><details><summary>Spolszczona lista kroków (kliknij aby rozwinąć / zwinąć)</summary>

   - Włącz listę filtrów **Adblock Warning Removal List** w zakładce **Zewnętrzne filtry**

   - Dodaj listę filtrów **Nano Defender Integration**:
      [`https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt
      `](https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt)

    - Wejdź do panelu sterowania uBlocka, zaznacz **Jestem zaawansowanym użytkownikiem** w karcie **Ustawienia**. Następnie kliknij na zębatkę, która się pojawiła obok tej opcji i zmień wartość "`unset`" dla wpisu "`userResourcesLocation`" na: `https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt`

      **Uwaga: Jeśli już wykorzystujesz opcję User Resources, to zamień uBlock Origin na Nano Adblocker lub ręcznie połącz (scal) zasoby z uBlock Origin**

   - Dodaj listę filtrów **Nano filters**:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt)

   - Dodaj listę filtrów **Nano filters - Whitelist**
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt)

   - (Opcjonalnie) dodaj listę filtrów Nano filters – Timer bypassing:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt)

      > Uwaga: Nano Defender miał wbudowaną pewną logikę Pomijania odliczania czasu, ale teraz to jest obsługiwane przez Nano Adblocker, możesz ręcznie zainstalować tą funkcjonalność do uBlocka Origin jeśli chcesz.
     </details></ol>

6. Ciesz się z działającego **Nano Defendera**!

<ul>

***

- Dzięki niemu filmik odpala się na ➡️ [**wiadomosci.wp.pl**/piekarz-bedzie-mogl-odmowic-sprzedania-chleba-pomysl-ziobry-moze-doprowadzic-do-absurdu-6203198272993409a](https://wiadomosci.wp.pl/piekarz-bedzie-mogl-odmowic-sprzedania-chleba-pomysl-ziobry-moze-doprowadzic-do-absurdu-6203198272993409a "https://wiadomosci.wp.pl/piekarz-bedzie-mogl-odmowic-sprzedania-chleba-pomysl-ziobry-moze-doprowadzic-do-absurdu-6203198272993409a"), bez niego w ogóle nie rusza. 

***

</ul></ul>



⚠️ **UWAGA!!!!** ⚠️ Jednakże INSTALACJA, jak i UŻYWANIE Nano Defender na WATERFOKSIE JEST NA WŁASNE RYZYKO, gdyż mimo wszystko mogą wystąpić pewne błędy oraz niechciane wykonania kodu, itd.

> - Firefox will inject content script to all opened tabs when the extension starts, this can cause it to malfunction, and could, in some case, allow unwanted code execution.
> - `a.inject` and `a.injectWithRuntime`, as well as every function that depends on them, will trip on Firefox CSP. The standard says extensions are excluded from CSP, so this is a bug in Firefox, but they seems to be not fixing it. 
> - Firefox does not allow redirecting to data URL for XMLHttpRequest, which breaks some of author's solutions.


## III. <sub><sup>(CHR)</sup></sub>OPERA
(wersja wideo - [www.youtube.com/watch?v=R5iB1-6B1A0](https://www.youtube.com/watch?v=R5iB1-6B1A0 "https://www.youtube.com/watch?v=R5iB1-6B1A0"))

1. Zainstaluj [**Extension Source Viewer**](https://addons.opera.com/pl/extensions/details/extension-source-viewer/?display=en "https://addons.opera.com/pl/extensions/details/extension-source-viewer/?display=en").

2. Wejdź na [**chrome.google.com/webstore**/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb](https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb "https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb") i kliknij na pasku adresu na ikonkę **CRX**, a następnie kliknij na `install`.

3. Wejdź na `opera://extensions`, a następnie kliknij zainstaluj przy **Nano Defender**, potwierdź jeszcze raz naciskając zainstaluj.

4. Jeśli używasz [Nano Adblockera](https://chrome.google.com/webstore/detail/nano-adblocker/gabbbocakeomblphkmmnoamkioajlkfo "https://chrome.google.com/webstore/detail/nano-adblocker/gabbbocakeomblphkmmnoamkioajlkfo") lista **Nano Defender Integration** powinna się automatycznie po chwili aktywować - opcjonalnie sprawdź  i aktywuj.

5. Jeśli używasz uBlocka Origin wykonaj dodatkowe kroki:

     (Strona pozwalająca na szybką subskrypcje filtrów: [jspenguin2017.github.io/uBlockProtector/](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/")):


    <ol><details><summary>Spolszczona lista kroków (kliknij aby rozwinąć / zwinąć)</summary>

   - Włącz listę filtrów **Adblock Warning Removal List** w zakładce **Zewnętrzne filtry**

   - Dodaj listę filtrów **Nano Defender Integration**:
      [`https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt
      `](https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt)

    - Wejdź do panelu sterowania uBlocka, zaznacz **Jestem zaawansowanym użytkownikiem** w karcie **Ustawienia**. Następnie kliknij na zębatkę, która się pojawiła obok tej opcji i zmień wartość "`unset`" dla wpisu "`userResourcesLocation`" na: `https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt`

      **Uwaga: Jeśli już wykorzystujesz opcję User Resources, to zamień uBlock Origin na Nano Adblocker lub ręcznie połącz (scal) zasoby z uBlock Origin**

   - Dodaj listę filtrów **Nano filters**:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt)

   - Dodaj listę filtrów **Nano filters - Whitelist**
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt)

   - (Opcjonalnie) dodaj listę filtrów Nano filters – Timer bypassing:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt)

      > Uwaga: Nano Defender miał wbudowaną pewną logikę Pomijania odliczania czasu, ale teraz to jest obsługiwane przez Nano Adblocker, możesz ręcznie zainstalować tą funkcjonalność do uBlocka Origin jeśli chcesz.
     </details></ol>

6. Ciesz się z działającego **Nano Defendera**!

<hr><blockquote><details><summary>Alternatywna metoda z użyciem <code>Download Chrome Extension</code>:</summary><br>

1. Zainstaluj [**Download Chrome Extension**](https://addons.opera.com/pl/extensions/details/download-chrome-extension-9/?display=en "https://addons.opera.com/pl/extensions/details/download-chrome-extension-9/?display=en").

2. Wejdź na [**chrome.google.com/webstore**/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb](https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb "https://chrome.google.com/webstore/detail/nano-defender/ggolfgbegefeeoocgjbmkembbncoadlb") i kliknij `Dodaj do Opera`.

3. Wejdź na `opera://extensions`, a następnie kliknij zainstaluj przy **Nano Defender**, potwierdź jeszcze raz naciskając zainstaluj 

4. Jeśli używasz [Nano Adblockera](https://chrome.google.com/webstore/detail/nano-adblocker/gabbbocakeomblphkmmnoamkioajlkfo "https://chrome.google.com/webstore/detail/nano-adblocker/gabbbocakeomblphkmmnoamkioajlkfo") lista **Nano Defender Integration** powinna się automatycznie po chwili aktywować - opcjonalnie sprawdź  i aktywuj.

5. Jeśli używasz uBlocka Origin wykonaj dodatkowe kroki:

     (Strona pozwalająca na szybką subskrypcje filtrów: [jspenguin2017.github.io/uBlockProtector/](https://jspenguin2017.github.io/uBlockProtector/ "https://jspenguin2017.github.io/uBlockProtector/")):


    <ol><details><summary>Spolszczona lista kroków (kliknij aby rozwinąć / zwinąć)</summary>

   - Włącz listę filtrów **Adblock Warning Removal List** w zakładce **Zewnętrzne filtry**

   - Dodaj listę filtrów **Nano Defender Integration**:
      [`https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt
      `](https://raw.githubusercontent.com/jspenguin2017/uBlockProtector/master/uBlockProtectorList.txt)

    - Wejdź do panelu sterowania uBlocka, zaznacz **Jestem zaawansowanym użytkownikiem** w karcie **Ustawienia**. Następnie kliknij na zębatkę, która się pojawiła obok tej opcji i zmień wartość "`unset`" dla wpisu "`userResourcesLocation`" na: `https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoResources.txt`

      **Uwaga: Jeśli już wykorzystujesz opcję User Resources, to zamień uBlock Origin na Nano Adblocker lub ręcznie połącz (scal) zasoby z uBlock Origin**

   - Dodaj listę filtrów **Nano filters**:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoBase.txt)

   - Dodaj listę filtrów **Nano filters - Whitelist**
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoWhitelist.txt)

   - (Opcjonalnie) dodaj listę filtrów Nano filters – Timer bypassing:
      [`https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt`](https://raw.githubusercontent.com/NanoAdblocker/NanoFilters/master/NanoFilters/NanoTimer.txt)

      > Uwaga: Nano Defender miał wbudowaną pewną logikę Pomijania odliczania czasu, ale teraz to jest obsługiwane przez Nano Adblocker, możesz ręcznie zainstalować tą funkcjonalność do uBlocka Origin jeśli chcesz.
     </details></ol>

6. Ciesz się z działającego **Nano Defendera**!

</details></blockquote><hr>
<br>


⚠️ **UWAGA!!!!** ⚠️ Nie gwarantuję, że Nano Defender będzie w pełni działał na Operze, gdyż nie obsługuje ona pewnych API, które Chrome obsługuje, więc może się zdarzyć, że coś nie będzie działać i niestety ze strony autora rozszerzenia nie ma wsparcia dla użytkowników Opery.