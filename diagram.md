# Diagram procesu projektu

```mermaid
flowchart TD
    START([START])

    A[Zbieranie wymagań]
    B[Projekt architektury]
    C[Implementacja<br/>- Interfejs użytkownika (UI)<br/>- Logika biznesowa<br/>- Baza danych / przechowywanie]
    D[Testy i walidacja]
    E[Wdrożenie]
    END([KONIEC])

    START --> A
    A --> B
    B --> C
    C --> D
    D --> E
    E --> END
