---
title: "Robot do zbioru borówki: jak działa selektywny zbiór i kiedy się opłaca"
seo_title: "Robot do zbioru borówki — jak działa i ile kosztuje"
description: "Jak robot do zbioru borówki rozpoznaje, chwyta i sortuje dojrzałe owoce, ile ludzi zastępuje, ile kosztuje zbiór za kg i jak sprawdzić go na własnej plantacji."
date: 2026-11-17
lang: pl
slug: robot-do-zbioru-borowki
cluster: machines
group: picking-robot
---

# Robot do zbioru borówki: jak działa selektywny zbiór i kiedy się opłaca

Robot do zbioru borówki robi to samo co ekipa zbieraczy: zbiera owoc po owocu. Kombajn otrząsający działa inaczej: zbiera cały krzew naraz. Od tej różnicy zależy cała ekonomika. Robot zachowuje jakość na rynek świeży, ale musi być na tyle szybki, żeby zastąpić ręce. Kombajn jest szybki, ale z owoców premium robi owoce do przetwórstwa. W tym poradniku wyjaśniamy, jak działa robot selektywny, gdzie są jego granice i jak ocenić, czy pasuje do Twojej plantacji.

## Co właściwie robi robot do zbioru borówki

Każdy robot selektywny powtarza dla każdego owocu te same cztery kroki, tysiące razy na godzinę:

1. **Widzi.** Kamery skanują krzew z kilku stron. Model wizyjny odróżnia owoce dojrzałe od zielonych, czerwonych i uszkodzonych, także te częściowo schowane za liśćmi.
2. **Decyduje.** Oprogramowanie wybiera, które owoce zebrać w tym przejeździe i w jakiej kolejności, żeby ramiona się nie zderzały i nie strącały owoców z gałązek.
3. **Zbiera.** Ramię podjeżdża do owocu, a miękki chwytak odrywa go delikatnym skrętem lub pociągnięciem, tak jak robią to palce zbieracza.
4. **Odkłada.** Owoc trafia do wyściełanego, chłodzonego pojemnika, a nie spada na ramę zbierającą.

Najtrudniejsza jest dojrzałość. Borówka zmienia kolor z czerwonego na niebieski w kilka dni, a nalot (biały wosk na skórce) to jedna z rzeczy, które sprawdza odbiorca. Robot, który ściera nalot albo zbiera czerwonawe owoce, nie spełni wymagań rynku świeżego, nawet jeśli jest szybki.

## Jak zbudowany jest CALIBER+

CALIBER+ to robot do selektywnego zbioru, który rozwijamy w TPF Labs. Jego założenia projektowe pokazują najważniejsze decyzje konstrukcyjne:

- **Dwa rzędy naraz.** Maszyna jedzie nad rzędem. Po dwa manipulatory z każdej strony pracują na pionowych wózkach, więc jeden przejazd obejmuje obie strony dwóch rzędów krzewów.
- **Ramiona SCARA.** Są szybkie i precyzyjne w płaszczyźnie poziomej, co pasuje do tego, jak owoce wiszą na krzewie. Wysokość obsługuje pionowy wózek.
- **Wizja AI do oceny dojrzałości.** Model trenowany na zbiorze 50 000 zdjęć borówki znajduje dojrzałe owoce i pomija zielone, przejazd po przejeździe.
- **Miękki chwytak hybrydowy.** Silikonowe palce ze wspomaganiem podciśnieniowym trzymają owoc z siłą poniżej 2 N, żeby skórka i nalot pozostały nienaruszone.
- **Chłodzony zasobnik.** Pojemnik 60 l spowalnia utratę jakości między krzewem a sortownią.
- **Szybka wymiana baterii.** Założenie projektowe to 12–14 godzin pracy dziennie, a wymiana baterii trwa poniżej minuty.

To założenia projektowe maszyny przed produkcją, a nie wyniki floty komercyjnej. Plantacje pilotażowe zmierzą je na własnych rzędach w 2027 roku.

## Robot, ekipa czy kombajn: co zmienia się na plantacji

| | Ekipa zbieraczy | Kombajn otrząsający | Robot selektywny |
|---|---|---|---|
| Jakość owoców | Rynek świeży | Głównie przetwórstwo | Rynek świeży (cel projektowy) |
| Dojrzałość | Wybierają zbieracze | Dojrzałe i zielone razem | Tylko dojrzałe, owoc po owocu |
| Potrzebni ludzie | Cała ekipa | Kierowca i sortowanie | Jeden operator na maszynę |
| Główny koszt | Płace, zakwaterowanie, dowóz | Cena maszyny, paliwo, straty | Opłata za sezon lub zakup |
| Główne ryzyko | Brak ludzi na czas | Owoce w niższej klasie | Nowa technologia |

Robot nie usuwa ludzi z plantacji. Zmienia ich pracę: mniej osób zbiera, a część obsługuje maszyny, kontroluje jakość i zajmuje się owocami.

## Kiedy robot się opłaca

Robot się opłaca, gdy spełnione są trzy warunki:

- **Sprzedajesz na rynek świeży.** Jeśli borówka idzie do przetwórstwa, kombajn jest tańszy w przeliczeniu na kilogram, a delikatność robota nic nie dodaje.
- **Brak rąk do pracy to Twoje wąskie gardło.** Jeśli tracisz owoce lub klasę, bo ekipa przyjeżdża za późno albo jest za mała, każda godzina pracy maszyny w szczycie jest warta więcej niż jej średni koszt.
- **Liczby za kilogram się zgadzają.** Zbiór ręczny kosztuje ok. 2,4 € za kilogram. Dzierżawa sezonowa CALIBER+ (Robot-as-a-Service) to 26 000 € za sezon z serwisem i oprogramowaniem, czyli ok. 1,9 € za kilogram zebranych owoców. Zakup od 80 000 €.

Dla 100 ton borówki na rynek świeży to ok. 240 000 € przy zbiorze ręcznym wobec ok. 190 000 € w modelu RaaS. Szczegółowy rachunek znajdziesz w artykule [kombajn do zbioru borówki — cena i koszt za kg](/blog/pl/kombajn-do-zbioru-borowki-cena-2026/).

## O co zapytać każdego dostawcę robota

1. **Zmierzone, a nie obiecane.** Poproś o kilogramy na godzinę, procent strat i udział zebranych niedojrzałych owoców, zmierzone na plantacji podobnej do Twojej.
2. **Twoje odmiany i rozstawa.** Kształt krzewu, rozstawa rzędów i odmiana zmieniają wszystko. Zapytaj, jak model wizyjny jest kalibrowany pod Twoje rośliny.
3. **Serwis w szczycie sezonu.** Zapytaj, jak szybko technik dojedzie na pole w tygodniu zbiorów i kto płaci za przestój.
4. **Do kogo należą dane.** Mapy dojrzałości i plon z rzędu mają wartość. Upewnij się, że je dostaniesz.
5. **Jak się wycofać.** Dobra oferta pozwala przetestować maszynę przed zobowiązaniem.

## Jak sprawdzić robota na własnych rzędach

Pilotaż CALIBER+ trwa 30/60/90 dni. Najpierw przegląd rzędów i kalibracja systemu wizyjnego pod Twoje odmiany. Potem autonomiczny zbiór na jednym hektarze z pomiarem dojrzałości, kalibru, strat i kosztu za kilogram. Na koniec dostajesz pełny raport i możliwość zablokowania stawki lub zakupu na kolejny sezon. Do podpisania umowy sezonowej nie ma żadnych zobowiązań finansowych.

Zapisy na pilotaże w sezonie 2027 są otwarte. Napisz na [orders@tpf-technology.com](mailto:orders@tpf-technology.com): areał, odmiany i termin zbioru. Więcej o robocie na stronie [CALIBER+ po polsku](/pl/).

## FAQ

**Czy robot naprawdę zbiera borówkę bez uszkodzeń?**
To główne wyzwanie konstrukcyjne. CALIBER+ ma miękki silikonowy chwytak ze wspomaganiem podciśnieniowym i docelową siłą chwytu poniżej 2 N, żeby skórka i nalot pozostały nienaruszone. Plantacje pilotażowe zmierzą poziom uszkodzeń na własnych owocach w 2027 roku.

**Jak szybki jest robot do zbioru borówki?**
Zależy to od maszyny, krzewu i plonu. Założenie projektowe CALIBER+ to 17 kg na godzinę na maszynę przy 12–14 godzinach pracy dziennie.

**Czy robot zastąpi całą ekipę?**
Nie. Zmniejsza liczbę osób potrzebnych do zbioru w szczycie. Nadal potrzebni są ludzie do obsługi maszyn, kontroli jakości i pracy w sortowni.

**Ile kosztuje robot do zbioru borówki?**
Dzierżawa sezonowa CALIBER+ to 26 000 € za sezon z serwisem i aktualizacjami, czyli ok. 1,9 € za kilogram. Zakup od 80 000 €.
