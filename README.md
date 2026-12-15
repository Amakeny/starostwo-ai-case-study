# Starostwo.AI: RAG chatbot dla urzędu powiatowego (case study)

**English summary.** Starostwo.AI is a Retrieval-Augmented Generation (RAG) chatbot prototype that answers residents' questions about procedures at a Polish county office (land surveying department): fees, required documents, deadlines, forms. Answers are grounded in a knowledge base built from public sources (BIP, county website, service cards) and returned with sources. I designed and built it end-to-end, using Claude Code as an AI pair-programmer, and I tested and own the result. It was presented in the final of Studencki Festiwal Biznesu 2026 (May 2026). The source code is in a private repository (proprietary licence, review on request); this repo is a public case study with no code, data or secrets.

[![Demo: kliknij, aby obejrzeć film (47 s)](media/demo.gif)](media/demo.mp4)

*Demo działającego prototypu (kliknij, aby obejrzeć pełny film, 47 s).*

## Jak to działa (architektura)

```mermaid
flowchart TD
    Q[Pytanie mieszkańca] --> G1{"Strażnicy wejścia: limit sesji, jailbreak, off-topic"}
    G1 -- blokada --> B[Bezpieczna odpowiedź]
    G1 --> C{Cache semantyczny}
    C -- trafienie --> A
    C -- brak --> R[Retrieval hybrydowy: ChromaDB + BM25]
    KB[(Baza wiedzy: BIP, karty usług PDF/DOCX)] --> R
    R --> I{Skan wstrzyknięć w pobranych dokumentach}
    I --> L[LLM gpt-4o-mini: odpowiedź tylko z kontekstu]
    L --> F[Wykrywanie formularza]
    F --> A[Odpowiedź + źródła + link do formularza]
```

---

## Problem

Mieszkańcy pytają urząd o to samo: "ile kosztuje wypis z rejestru gruntów?", "jakie dokumenty złożyć?", "w jakim terminie?", "w którym pokoju?". Odpowiedzi są rozproszone po stronach BIP, kartach usług w PDF i przepisach. Zwykły chatbot LLM zmyśla kwoty i terminy, a w urzędzie błędna kwota albo zły formularz to realny koszt dla obywatela.

## Rozwiązanie

System RAG, który zamiast "wymyślać" odpowiedzi, wyszukuje fragmenty bazy wiedzy i odpowiada wyłącznie na ich podstawie, podając źródła i link do właściwego formularza.

1. **Ingestion**: wbudowana baza wiedzy (procedury, opłaty, formularze) oraz import kart usług PDF/DOCX do bazy wektorowej (pdfplumber, PyMuPDF jako fallback).
2. **Retrieval**: wyszukiwanie hybrydowe (wektory ChromaDB + BM25), kilka najlepiej dopasowanych fragmentów z progiem podobieństwa; osobne reguły dla pytań o godziny pracy i gminy.
3. **Odpowiedź**: LLM (gpt-4o-mini, temperatura 0,1) dostaje tylko pobrany kontekst; odpowiedź zawiera źródła i, gdy to pytanie o druk, link do formularza.

## Jak to wygląda

![Ekran startowy: czat dla mieszkańców, po lewej widoczny pipeline RAG i statystyki bazy wiedzy](media/01-pytanie.png)
*Ekran startowy: czat dla mieszkańców z gotowymi pytaniami (geodezja, budownictwo). Po lewej pipeline RAG i statystyki bazy wiedzy (28 dokumentów, 311 fragmentów).*

![Pipeline RAG w trakcie generowania odpowiedzi](media/02-pipeline.png)
*Po wysłaniu pytania kolejne etapy pipeline'u (embedding, wyszukiwanie w ChromaDB, retrieval top-4, generowanie) zapalają się na żywo.*

![Odpowiedź z listą wymaganych dokumentów i znacznikami źródeł](media/03-odpowiedz-zrodla.png)
*Odpowiedź oparta na pobranych fragmentach: 4 znalezione dokumenty, tagi źródeł (faq, wypis_wyrys, geodezja), czas odpowiedzi 2,7 s.*

![Small talk obsłużony bez wyszukiwania w bazie](media/04-small-talk.png)
*Small talk („Dzięki!”) jest rozpoznawany i obsługiwany bez wyszukiwania w bazie: 0 znalezionych dokumentów, 52 ms.*

## Jakość i testy

- **Testy automatyczne**: pytest, **173 przypadki testowe w 21 klasach** (stan bazowy z 23.05.2026; 123 funkcje testowe, parametryzacja rozszerza je do 173). Testy były obecne od pierwszego commita, a suita rosła razem z systemem. Klasy m.in.: TestKnowledgeBase, TestJailbreakDetection, TestSecurityCounters, TestAlerts, TestEviction, TestRetryLogic, TestConcurrentSessions, TestKatalogGmin.
- **Ewaluacja odpowiedzi end-to-end (GRT, Ground Truth Reliability Test)**: fakty wyciągane z kart usług i dokumentów urzędu, bot odpytywany o każdy fakt, odpowiedź oceniana przez model-sędziego (LLM-as-judge, jeden sędzia dla wszystkich rekordów) w 4 kategoriach: poprawna, częściowa, halucynacja, brak odpowiedzi. **Zestaw 150 pytań** (stan bazowy 23.05.2026). Zestaw był audytowany: pozycje-zaślepki bez uzupełnionego oczekiwanego faktu, które liczyłyby się jako porażki systemu, zostały usunięte przed pomiarem.
  - Wynik jakościowo: system jest **konserwatywny**, częściej odmawia odpowiedzi niż halucynuje. Wyniki procentowe są dostępne na rozmowie.
  - Sama miara jest elementem projektu: sędzia jest częścią definicji metryki, a zestaw pytań był audytowany tak samo rygorystycznie jak system.

## Bezpieczeństwo

Zabezpieczenia wbudowane w prototyp (kod do wglądu na życzenie):

- ochrona przed jailbreakiem i pytaniami spoza tematu (reguły bez wywołania API),
- skan pobranych dokumentów pod kątem wstrzykiwania poleceń (prompt injection),
- limity zapytań (rate limiting) na endpointach, w tym uploadzie PDF,
- RODO: anonimizacja adresów IP do podsieci /24 i 30-dniowa retencja logów zapytań,
- liczniki zdarzeń bezpieczeństwa i alerty godzinowe.

**Zewnętrzny code review (kwiecień 2026)** wskazał **4 krytyczne znaleziska bezpieczeństwa, wszystkie zamknięte następnego dnia**. Dodatkowo przeprowadziłem audyt z modelem AI w roli audytora.

## Moja rola

Cały system — architekturę, kod, testy i ewaluację — zaprojektowałem i zbudowałem sam, z Claude Code jako asystentem programistycznym (AI pair-programming). Odpowiadam za decyzje projektowe, jakość i wynik. Projekt prezentowałem w finale Studenckiego Festiwalu Biznesu 2026.

## Stack

Python (ok. 5,5 tys. linii kodu aplikacji; 118 commitów, 10.04–28.05.2026), FastAPI, Uvicorn, ChromaDB, sentence-transformers (paraphrase-multilingual-MiniLM-L12-v2), BM25, OpenAI API (gpt-4o-mini), Pydantic Settings, Docker Compose, pytest. Wdrożenie demo na VPS za reverse proxy z automatycznym TLS.

## Demo

Pełny film (47 s, z podpisami): [media/demo.mp4](media/demo.mp4). Pytania i odpowiedzi w demo są prawdziwymi wynikami działającego prototypu (wdrożenie demo na VPS).

## Kontakt

Bartosz Panasiuk · [LinkedIn](https://www.linkedin.com/in/bartosz-panasiuk)

---

*Repozytorium zawiera wyłącznie opis. Kod źródłowy, baza wiedzy i konfiguracja pozostają prywatne. To prototyp studencki oparty na publicznych informacjach urzędu, nie oficjalna usługa starostwa.*
