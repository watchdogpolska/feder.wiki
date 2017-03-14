# Opis projektu

## Opis skrócony

Potrzebujemy mechanizmu do automatycznego wysyłania wniosków o informację do dużej liczby podmiotów, automatycznego przyjmowania odpowiedzi, udostępnienia otrzymanych odpowiedzi do analizy pod wybranym kątem przez masowo angażowanych do tego zadania obywateli oraz upubliczniania zweryfikowanych odpowiedzi i zestawień uzyskanych danych.

## Cele

1.  Szybka i zbiorowa analiza danych nieistniejących w żadnych repozytoriach i nie istniejących w formie możliwej do odczytu maszynowego. Do wykorzystywania w kampaniach rzeczniczych lub jako dowody w systemie tworzenia prawa.
2.  Masowa edukacja obywatelska na temat tego, jakie informacje można uzyskać od władz i jak wyglądają ich odpowiedzi oraz korespondencja z nimi, a także jak sprawdzać wypowiedzi pojawiające się w debacie publicznej.

## Dodatkowe oczekiwanie

Aplikacja uniwersalna, do przystosowania dla różnych akcji przez różne organizacje.

## Zasada działania

![Diagram sekwencyjny](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=RmVkZXItPlVyesSFZCBnbWlueTogd25pb3NlayBvIGluZm9ybWFjamUgcHVibGljem7EhSDigJMgZS1tYWlsCgAtDC0-AEkFOiBvZHBvd2llZMW6AB8MT2J5d2F0ZWwgMQAgCXphcHl0YW5pZSBvIHN0YW4gc3ByYXd5AFwFc3Ryb25hIFdXV1cKAIEfBwA4CgBXDXVyesSZZHUgaSBhbmtpZXRhAGEKMgAqQTIAOTJ3eXBlxYJuaW9uYQCBCQkAgmEHAIIaB3BvcsOzd24AgXUFAIEuBgCBPQgKCm9wdCAKICAgIACDFAdaZXNww7PFgjogcG93aWFkb21pZW5pZSB6ZXNwb8WCdSBvIHJvemJpZcW8bm_Fm2NpYWNoADsFADEIADcMb2NlAIEMCSBpAIMgCXppAHcJACwOAIFJCWJyYQCBQwtlbmQKAIMNCACBFgphcmt1c3oga2Fsa3VsYWN5am55IHogZGFueW1pCg&s=default)

```
Feder->Urząd gminy: wniosek o informacje publiczną – e-mail
Urząd gminy->Feder: odpowiedź – e-mail
Obywatel 1->Feder: zapytanie o stan sprawy – strona WWWW
Feder->Obywatel 1: odpowiedź urzędu i ankieta
Obywatel 2->Feder: zapytanie o stan sprawy – strona WWWW
Feder->Obywatel 2: odpowiedź urzędu i ankieta
Obywatel 2->Feder: wypełniona ankieta
Feder->Feder: porównanie ankiet urzędu

opt 
    Feder->Zespół: powiadomienie zespołu o rozbieżnościach
    Zespół->Zespół: ocena ankiet i odpowiedzi urzędu
    Zespół->Feder: wybrana ankieta
end

Feder->Zespół: arkusz kalkulacyjny z danymi
```

## Opis szczegółowy aplikacji

1.  Baza instytucji z adresami i różnymi ważnymi danymi dodatkowymi – województwo, powiat, kod GUS – TERYT, typ gminy.
2.  Zbiorcza wysyłka e-maili.
3.  Odpowiadanie wprost do systemu tj. import odpowiedzi z przyporządkowaniem do sprawy (wniosku).
4.  Możliwość rejestrowania się, a następnie analizowania danych (podgląd dostępny dla użytkownika niezarejestrowanego).
    1.  Ankieta, którą mają wypełnić osoby analizujące otrzymane odpowiedzi.
    2.  Tabelaryczne porównywanie odpowiedzi po kilku analizach.
    3.  Automatyczny wybór zestawu odpowiedzi przy zgodnych analizach.
    4.  Powiadomienie w przypadku rozbieżnych analiz
    5.  Decydujące rozstrzygnięcie przez zespół o prawidłowej odpowiedzi z blokadą dalszej analizy.
5.  Podgląd korespondencji w formie ciągłego chatu (z ewentualnymi załącznikami).
6.  System grywalizacji – możliwość zbierania punktów/kolekcjonowania odznak, itp.
7.  Komponent mediów społecznościowych pozwalający zachęcić innych do działania lub podzielić się okryciem, np. tym, że jakaś gmina ma ciekawe dane – w taki sposób, aby osoby związane z dzielącym się mogły bez trudu zapoznać się z danymi.
8.  Zestawienie spraw, w których instytucje nie udostępniły informacji lub nie udzieliły odpowiedzi celem sporządzenia i wysłania skargi w formie tradycyjnej.

## Przykłady zastosowań

### Przepisywanie skróconych informacji i dostarczanie danych liczbowych

W 2012 Sieć Obywatelska Watchdog Polska włączyła się w kampanię przeciw zmianom w ustawie o zgromadzeniach. Zmiany wprowadzano pod wpływem zamieszek przy okazji Dnia Niepodległości w Warszawie. Miały one zwiększać kontrolę i de facto nakładać duże obowiązki na organizatorów zgromadzeń. Celem zbierania danych było uzyskanie informacji możliwych do pokazania parlamentarzystom, o tym że zmiany które chcą wprowadzić dotkną także organizatorów zgromadzeń w małych miejscowościach. Przekaz miał uświadomić, że zmian prawa nie można dokonywać bez widzenia całości obszaru, którego będą one dotyczyły oraz że zmiany mogą zamrozić i tak niewielką aktywność obywatelską.

Aby dowiedzieć się jak wglądają zgromadzenia w małych miejscowościach (duże często mają rejestr w formie możliwej do odczytu w BIPie), Sieć Obywatelska Watchdog Polska wysłała wniosek o informację do wybranych urzędów gmin o:.

* skany wszystkich wniosków zgłaszających zgromadzenie za lata 2010-2012
* skany ewentualnych decyzji odmawiających zgłaszanie zgromadzenia za lata 2010-2012

Z otrzymanych odpowiedzi można było uzyskać głównie dane jakościowe:
* jakie podmioty zgłaszają zgromadzenia (czy są to osoby indywidualne, związki zawodowe, kościoły, organizacje)
* w jakiej sprawie są te zgromadzenia organizowane oraz dane ilościowe
* ile rocznie zgłasza się zgromadzeń (zwłaszcza w mniejszych miejscowościach)

### Dostarczanie danych liczbowych

W 2012 roku zwiększyła się nieco aktywność obywatelska w zakresie wnioskowania o informację. Był to wynik błędów rządu przy nowelizacji ustawy o dostępie do informacji publicznej i dużego nagłośnienia medialnego. Częściowo zapewne także wynik aktywności Sieci Obywatelskiej Watchdog Polska i innych organizacji. Nie bez znaczenia jest, że firmy zbierające dane, nauczyły się korzystać z prawa do informacji, co szczególnie oburza urzędników. Lobbing urzędników był i jest na tyle skuteczny, że coraz więcej szanowanych osób zabierających głos w debacie publicznej powtarza sformułowanie o „nadużywaniu prawa do informacji” Ponieważ może to skutkować realnymi zmianami w prawie, Sieć Obywatelska Watchdog Polska wysłała do wszystkich urzędów gmin (2500) wniosek, który miał zweryfikować jaki jest faktyczny stan wnioskowania i zbadać jakie dane są w ogóle dostępne. Wyniki pokazały, że realny poziom wnioskowania jest bardzo niski – od kilku do kilkudziesięciu wniosków rocznie (poza największymi miastami i ekstremalnymi sytuacjami), a wzrost pomiędzy 2011 i 2012 roku jest znikomy.

Aby uzyskać te informacje, Sieć Obywatelka Watchdog Polska zadała następujące pytania:

1.  Ile wniosków o informację publiczną otrzymał urząd w 2011 roku 
2.  Ile wniosków o informację publiczną otrzymał urząd w 2012 roku 
3.  Udostępnienie ewidencji wniosków o informację publiczną za 2011 rok.
Jeżeli ewidencja prowadzona jest w formie elektronicznej, żądamy udostępnienia w postaci pliku w formacie dokumentu tekstowego lub arkusza kalkulacyjnego. Jeżeli ewidencja/rejestr nie jest prowadzony w formie elektronicznej, wnosimy o udostępnienie informacji w postaci skanu, z dokonaniem niezbędnych wyłączeń dotyczących ochrony prywatności wnioskujących osób.
4.  Udostępnienie ewidencji wniosków o informację publiczną za 2012 rok. Jeżeli ewidencja prowadzona jest w formie elektronicznej, żądamy udostępnienia w postaci pliku w formacie dokumentu tekstowego lub arkusza kalkulacyjnego. Jeżeli ewidencja/rejestr nie jest prowadzony w formie elektronicznej, wnosimy o udostępnienie informacji w postaci skanu, z dokonaniem niezbędnych wyłączeń dotyczących ochrony prywatności wnioskujących osób.

Dane, które można uzyskać dzięki masowej analizie obywatelskiej to:

*   Ile wniosków wpłynęło w 2011 roku? LICZBA
*   Ile wniosków wpłynęło w 2012 roku? LICZBA
*   Czy załączona została ewidencja wniosków za 2011 rok? TAK/NIE
*   Czy załączona została ewidencja wniosków za 2012 rok? TAK/NIE
*   Kiedy wniosek został zrealizowany? FORMAT DATY
*   Czy urząd twierdzi, że żądanie dotyczy informacji przetworzonej? odhaczenie jeśli tak
*   Czy za przygotowanie informacji zażądano opłaty/sugerowano opłatę? odhaczenie jeśli tak
*   Czy napisano, że konieczne jest przedłużenie czasu potrzebnego na odpowiedź? odhaczenie jeśli tak
*   Czy w tej gminie wystąpiła sytuacja braku ewidencji, ale w zamian pojawiły się skany wniosków? odhaczenie jeśli tak
*   Czy w tej gminie wystąpiła sytuacja braku ewidencji, ale w zamian w odpowiedzi pojawił się opis złożonych wniosków? odhaczenie jeśli tak

# Instytucje

Ten moduł ma umożliwiać przeglądanie instytucji, które były w naszym zainteresowaniu i do których już złożyliśmy wnioski. Stanowi także zasób wiedzy niezbędny do składania kolejnych wniosków.

Obiekt „Instytucja” powinien w szczególności gromadzić dane w zakresie:

*   nazwa,
*   adres (opcjonalne),
*   adresy e-mail (wiele, opcjonalne),
*   kod TERYT (opcjonalne)
*   tagi (opcjonalne)

Publiczny widok wykazu instytucji ma umożliwić wyświetlenie listy urzędów, w tym dane w zakresie:
*   nazwy,
*   liczby spraw,

Widok ten ma umożliwiać filtrowanie instytucji według:
* posiadania otwartej sprawy (TAK),
* regionu kraju (zob. → TERYT),
* tagów,
* monitoringu.

Widok pojedynczej organizacji ma zapewnić:
* wyświetlenie listy otwartych spraw (z opisem monitoringu → monitoring)
* wyników spraw zamkniętych,
* dane adresowe,
* tagi,
* okruszki (breadcrumb) regionu (→ TERYT).

## TERYT

TERYT (Krajowy Rejestr Urzędowy Podziału Terytorialnego Kraju) to rejestr urzędowy podziału terytorialnego kraju prowadzony przez GUS. Jesteśmy zainteresowani tylko podzbiorem SIMC, który gromadzi dane w rozkładzie na województwa, powiaty, gminy.

Moduł jest niezbędny, aby dane gromadzone w systemie można było w przyszłości prezentować w formie kartogramu.

### Opis struktury zbioru SIMC

Udostępniane są dane w formacie XML, ale w formie „płaskiej”. Konieczne jest nadanie tym danym formy zhierarchizowanej i przechowywanie ich w taki sposób, aby można było w prosty sposób poznanie dzieci, rodzica, a także sporządzenie śladu z okruszków (breadcrumb).

# Monitoring

W powiązaniu do monitoringu gromadzone są informacje o prowadzonych sprawach.

Obiekt monitoringu powinien przechowywać informacje w zakresie:

*   tytułu monitoringu,

*   opisu HTML.

Widok pojedynczego monitoringu ma zapewniać dostęp do:

*   wykazu instytucji monitorowanych, w tym osobno wykaz nieprzeanalizowanych i przeanalizowanych – Może zobacz → Instytucje i wykaz instytucji,

*   opis celu monitoringu,

*   postęp monitoringu,

*   eksport wyników.

# Sprawa

Sprawa to abstrakcyjny twór służący do gromadzeniu dokumentów o postępowaniu wobec konkretnego urzędu w konkretnej sprawie.

Obiekt sprawa musi w szczególności gromadzić następujące dane:

*   relacje do monitoringu,

*   relacje do instytucji monitorowanej,

Jeżeli to możliwe myślę, że cenne byłoby prezentowanie historii korespondencji (dokumentów chronologicznie) w formie „facebook chat-like” zamiast wymuszać otwarcia każdego dokumentu osobno.

Korespondencja w sprawie może odbywać się nie tylko pomiędzy wnioskodawcą, a skarżącym (→ dokument), zwłaszcza w przypadku konieczności egzekwowania odpowiedzi.

Dane z analizy (wyniki ankiet) publikujemy _as soon as possible_<span><span>bez ich wstępnej analizy.</span></span>

W dokumentacji przyjęto następujący abstrakcyjny (nie ma wymogu odwzorowania w bazie danych) status sprawy:

*   brak analiz – nie publikujemy analiz

*   jedna analiza – nie publikujemy analiz

*   rozbieżne odpowiedzi – publikujemy wszystkie analizy,

*   spójne odpowiedzi – publikujemy jedną odpowiedź i wszystkie komentarze,

*   rozstrzygnięta – publikujemy jedną odpowiedź i jej komentarz,

Na widoku sprawy konieczne jest:

*   zapewnić zespołowi wykaz zgłoszeń, ich opis oraz możliwość szybkiego zamknięcia zgłoszeń.

W przypadku publikacji analizy konieczne jest oznaczenie osób współtworzących jej przygotowanie.

# Praca

Obiekt „Praca” grupuje dane w zakresie:

*   odwołanie do poprawnej odpowiedzi (1:1) - automatycznie uzupełniane lub z rozstrzygnięcia,

*   informacje o rozstrzygnięciu zespołu (TAK/NIE) – zamyka możliwość analizy otwierając zgłoszenie

Na stronie widoku pracy winny być zawarte dane w zakresie:

*   zakomunikować możliwość rozpoczęcia analizy po zarejestrowaniu (niezalogowany) lub niezwłocznie (użytkownik zarejestrowany) (→ uprawnienia)

W przypadku spraw rozstrzygniętych konieczne jest umożliwienie zgłoszenia nieprawidłowości w 1 polu tekstowym (→zgłoszenia).

W przypadku spraw rozbieżnych konieczne jest powiadomienie zespołu o rozbieżnościach (→ zgłoszenia).

# Ankieta

Ankieta to rdzeń tego projektu.

Możemy wyróżnić ankietę białą (czystą) stanowiącą szablon i kwestionariusz (ankietę przypisaną do pracy). Służący do przetwarzania dokumentów zgromadzonych w sprawie.

Szablon ankiety może nie podlegać zmianie w czasie monitoringu.

Szablon ankiety musi w szczególności gromadzić dane w zakresie:

*   opisie wypełnienia,

*   pytaniach:

    *   treść pytania,

    *   typ pola (checbkox, liczbowe, tekstowe, wielowierszowe),

    *   pomocy do pytania.

Obiekt ankiety przypisanej do pracy winien w szczególności gromadzić dane w zakresie:

*   relacja do szablonu ankiety,

*   relacja do pracy,

*   treść udzielonych odpowiedzi.

Wypełnienie ankiety (przeprowadzenie analizy) musi w odpowiedni sposób wpływać na ej status oraz zakres publikowanych danych o sprawie.

# Zgłoszenia

Obiekt „Zgłoszenie” powinien zawierać dane co najmniej w zakresie:

*   autor – opcjonalne dla zgłoszeń automatycznych,

*   data utworzenia,

*   sprawa,

*   status (otwarte, zamknięte)

*   rodzaj ze względu na źródło jej wytworzenia.

Każda zmiana statusu zgłoszenia (w tym utworzenie) to powiadomienie zespołu na zamkniętą listę mailingową, gdzie ewentualnie będzie odbywać się dyskusja. Nagłówki powiadomienia powinny sprzyjać wątkowaniu powiadomień zgłoszenia w popularnych klientach pocztowych.

Winno powstać automatyczne automatyczne zgłoszenie w szczególności, gdy:

*   sprawa nie przeszły analizy formalnej

*   upłynął termin 14 dni od złożenia wniosku, a niezarejestrowano żadnych dokumentów pochodzących od urzędu w sprawie,

*   powtórna analiza wskazała rozbieżne odpowiedzi

# Dokument

Dokument to każde pismo przychodzące, wychodzące lub notatka z rozmowy telefonicznej.

Obiekt dokumentu powinien zawierać w szczególności dane w zakresie:

*   relacje do sprawy,

*   tytuł – w miarę możliwości opcjonalny,

*   treść,

*   załączniki,

Musi istnieć kolejka spraw nieprzypisanych dla np. wprowadzenia pism analogowych lub wysłanych na inne skrzynki e-mail przez osoby niezorientowane i niezainteresowane konkretnymi monitoringami.

Dokumenty muszą być rejestrowane w sprawie automatycznie z skrzynki e-mail. Może to się odbywać w oparciu o unikalny adres e-mail sprawy, który można zamieścić w treści wniosku jako wiążąca forma odpowiedzi, a także jako adresat takiego wniosku.

Fantastycznie byłoby obsługiwać import wiadomości e-mail z zachowaniem formatu HTML i zachowaniem „in-line image”.

Wydaje się cenną funkcją eksport pierwotnej wiadomości do pliku *.eml.