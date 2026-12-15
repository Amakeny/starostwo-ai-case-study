# Starostwo.AI: RAG chatbot dla urzędu powiatowego (case study)

**English summary.** Starostwo.AI is a Retrieval-Augmented Generation (RAG) chatbot prototype that answers residents' questions about procedures at a Polish county office (land surveying department): fees, required documents, deadlines, forms. Answers are grounded in a knowledge base built from public sources (BIP, county website, service cards) and returned with sources. I designed and built it end-to-end, using Claude Code as an AI pair-programmer, and I tested and own the result. It was presented in the final of Studencki Festiwal Biznesu 2026 (May 2026). The source code is in a private repository (proprietary licence, review on request); this repo is a public case study with no code, data or secrets.

> Status: szkic. Pozycje oznaczone **TODO** nie są potwierdzone w repozytorium z kodem i wymagają weryfikacji przed publikacją.

---

## Problem

Mieszkańcy pytają urząd o to samo: "ile kosztuje wypis z rejestru gruntów?", "jakie dokumenty złożyć?", "w jakim terminie?", "w którym pokoju?". Odpowiedzi są rozproszone po stronach BIP, kartach usług w PDF i przepisach. Zwykły chatbot LLM zmyśla kwoty i terminy, a w urzędzie błędna kwota albo zły formularz to realny koszt dla obywatela.

## Rozwiązanie

System RAG, który zamiast "wymyślać" odpowiedzi, wyszukuje fragmenty bazy wiedzy i odpowiada wyłącznie na ich podstawie, podając źródła i link do właściwego formularza.

1. **Ingestion**: wbudowana baza wiedzy (procedury, opłaty, formularze) oraz import kart usług PDF/DOCX do bazy wektorowej (pdfplumber, PyMuPDF jako fallback).
2. **Retrieval**: wyszukiwanie hybrydowe (wektory ChromaDB + BM25, wdrożone 2026-05-21), top-k = 6 fragmentów, próg podobieństwa 0,30; reguły dla zapytań o godziny pracy i gminy (force-inject).
3. **Odpowiedź**: LLM (gpt-4o-mini, temperatura 0,1) dostaje tylko pobrany kontekst; odpowiedź zawiera źródła i, gdy to pytanie o druk, link do formularza.

## Diagram

```mermaid
flowchart TD
    Q[Pytanie mieszkańca] --> G1{Straznicy wejscia: limit sesji, jailbreak, off-topic}
    G1 -- blokada --> B[Bezpieczna odpowiedz]
    G1 --> C{Cache semantyczny}
    C -- trafienie --> A
    C -- brak --> R[Retrieval hybrydowy: ChromaDB + BM25]
    KB[(Baza wiedzy: BIP, karty uslug PDF/DOCX)] --> R
    R --> I{Skan wstrzykniec w pobranych dokumentach}
    I --> L[LLM gpt-4o-mini: odpowiedz tylko z kontekstu]
    L --> F[Wykrywanie formularza]
    F --> A[Odpowiedz + zrodla + link do formularza]
```

## Jakość i testy

- **Testy automatyczne**: pytest, **173 przypadki testowe w 21 klasach** (stan bazowy z 23.05.2026; 123 funkcje testowe, parametryzacja rozszerza je do 173). Testy były obecne od pierwszego commita, a suita rosła razem z systemem. Klasy m.in.: TestKnowledgeBase, TestJailbreakDetection, TestSecurityCounters, TestAlerts, TestEviction, TestRetryLogic, TestConcurrentSessions, TestKatalogGmin. Źródło: vault, `Draft/06-evaluation.md` i `Draft/00-SPEC.md` (rozdział monografii, baseline 23.05.2026). Liczba 147 w CLAUDE.md repozytorium jest nieaktualna.
- **Ewaluacja odpowiedzi end-to-end (GRT, Ground Truth Reliability Test)**: fakty wyciągane z kart usług i dokumentów urzędu, bot odpytywany o każdy fakt, odpowiedź oceniana przez model-sędziego (LLM-as-judge, jeden sędzia dla wszystkich rekordów) w 4 kategoriach: poprawna, częściowa, halucynacja, brak odpowiedzi. **Zestaw 150 pytań** (stan bazowy 23.05.2026). Liczba 161 z CLAUDE.md repozytorium prawdopodobnie dotyczy wcześniejszego, nieoczyszczonego zestawu (**TODO**: potwierdzić; vault tego wprost nie mówi): audyt znalazł pozycje-zaślepki bez uzupełnionego oczekiwanego faktu, które liczyły się jako porażki systemu; po ich usunięciu został zestaw 150 pytań (źródło: `Draft/06-evaluation.md`). Liczbę usuniętych pozycji vault podaje jako nieustaloną, więc jej nie podaję.
  - Wynik jakościowo: system jest **konserwatywny**, częściej odmawia odpowiedzi niż halucynuje (źródło: `Draft/00-SPEC.md`). Wyniki procentowe są dostępne na rozmowie.
  - Sama miara jest elementem projektu: sędzia jest częścią definicji metryki, a zestaw pytań był audytowany tak samo rygorystycznie jak system.

## Bezpieczeństwo

Zakres opisany w historii commitów prototypu (do weryfikacji na życzenie rekrutera, kod w prywatnym repo):

- ochrona przed jailbreakiem i pytaniami spoza tematu (reguły bez wywołania API),
- skan pobranych dokumentów pod kątem wstrzykiwania poleceń (prompt injection),
- limity zapytań (rate limiting) na endpointach, w tym uploadzie PDF,
- uwierzytelnianie panelu admina nagłówkiem (przeniesione z parametru w URL), porównanie haseł w czasie stałym,
- RODO: anonimizacja adresów IP do podsieci /24 i 30-dniowa retencja logów zapytań,
- liczniki zdarzeń bezpieczeństwa i alerty godzinowe.

**Zewnętrzny code review (kwiecień 2026)**: wykonany przez eksperta IT, wskazał **4 krytyczne znaleziska bezpieczeństwa, wszystkie zamknięte następnego dnia**. Dodatkowo audyt wewnętrzny z 26.04.2026 (model w roli audytora). Źródła: vault, `Draft/00-SPEC.md` i `Draft/05-process.md`; CV master §3.1. Dokładna data review nie jest zapisana w vaulcie (tylko "kwiecień").

## Moja rola

Zaprojektowałem i zbudowałem system od początku do końca (architektura, baza wiedzy, retrieval, zabezpieczenia, testy, ewaluacja), pracując z Claude Code jako programistą-partnerem AI. Sam testowałem wynik, podejmowałem decyzje projektowe i odpowiadam za efekt. Prototyp trafił do finału Studenckiego Festiwalu Biznesu 2026.

**TODO**: zweryfikować treść tego akapitu względem współautorstwa. Licencja w prywatnym repo wymienia drugą osobę jako współposiadacza praw autorskich; należy ustalić, czy sformułowanie "całość moja" jest zgodne ze stanem faktycznym.

## Stack

Python (ok. 5,5 tys. linii kodu aplikacji; 118 commitów, 10.04-28.05.2026; źródło: CV master §3.1), FastAPI, Uvicorn, ChromaDB, sentence-transformers (paraphrase-multilingual-MiniLM-L12-v2), BM25, OpenAI API (gpt-4o-mini), Pydantic Settings, Docker Compose, pytest. Wdrożenie demo na VPS za reverse proxy z automatycznym TLS.

## Demo

Film demo: LINK

## Kontakt

Kontakt: **TODO** (profil GitHub / LinkedIn; bez e-maila i telefonu w repozytorium).

---

*Repozytorium zawiera wyłącznie opis. Kod źródłowy, baza wiedzy i konfiguracja pozostają prywatne.*
