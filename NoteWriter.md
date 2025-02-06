## Abstrakt

Aplikacja umożliwia automatyczne nagrywanie spotkań, transkrypcję mowy na tekst, generowanie notatek oraz zarządzanie wydarzeniami z kalendarza. Projekt oferuje funkcje takie jak:
- nagrywanie okien aplikacji (wideo i audio)
- przetwarzanie mowy na tekst przy użyciu modelu Whisper
- automatyczne generowanie notatek (`.docx`)
- integracja z Google Calendar, aby synchronizować spotkania
- możliwość przeglądania zapisanych nagrań i notatek

Projekt ma na celu usprawnienie procesu robienia notatek ze spotkań online, zapewniając użytkownikom narzędzie do łatwego dokumentowania przebiegu konfernecji i przechowywania informacji.

---

## Cele Projektu

- **Automatyzacja** – zautomatyzowanie procesu robienia notatek ze spotkań, co pozwala zaoszczędzić czas użytkowników
- **Integracja z narzędziami** – zapewnienie płynnej współpracy z popularnymi platformami do wideokonferencji (Zoom, Google Meet, MS Teams)
- **Prostota i intuicyjność** – stworzenie aplikacji o prostym interfejsie, z której można łatwo korzystać w trakcie spotkań

---

## Autorzy
- **Aleksandra Adamiak**
- **Maja Chlipała**
- **Joanna Furtak**
- **Julia Mikrut**

---

## Struktura projektu

- **`.idea`**
  - **`inspectionProfiles`**
    - profiles_settings.xml
  - .gitignore
  - .name
  - misc.xml
  - modules.xml
  - projekt_2025.iml
  - vcs.xml
- **`apka`**
  - **`app`**
    - **`__pycache__`**
    - **`backend`**
      - **`__pycache__`**
      - __init.py__
      - config.py
      - google_calendar_integration.py
      - models.py
      - note.py
      - recording.py
      - routes.py
      - screenshot.py
      - summary.py
      - teams_integration.py
      - test_routes.py
      - zoom_integraion.py
    - **`frontend`**
      - **`static`**
        - events.js
        - logo.ico
        - logoo.png
        - my_notes.js
        - notes.js
        - record.js
        - styles.css
        - stylesEvents.css
        - stylesRecord.css
        - stylesRecordings.css
        - styles_do_my_notes.css
        - tlo.png
      - **`templates`**
        - index.html
        - my_events.html
        - my_events2.html
        - my_google_calendar.html
        - my_notes.html
        - my_recordings.html
        - record.html
    - **`instance`**
      - database.db
    - **`recordings`**
      - **`screenshots`**
    - main.py
    - requirements.txt
- **`dokumentacja`**
  - api_endpoints.md
  - dokumentacja_backend.md
  - dokumentacja_frontend.md
  - [dokumentacja_inżynierii_wymagań.md](https://github.com/DevStranger/NoteWriter/blob/main/dokumentacja/dokumentacja_in%C5%BCynierii_wymaga%C5%84.md)
  - inżynieria_wymagań.pdf
  - [uruchamianie_aplikacji.md](https://github.com/DevStranger/NoteWriter/blob/main/dokumentacja/uruchamianie_aplikacji.md)
  - [założenia_projektowe.md](https://github.com/DevStranger/NoteWriter/blob/main/dokumentacja/za%C5%82o%C5%BCenia_projektowe.md)
- **`instance`**
  - database.db
- **`projekt_2025`**
  - **`.idea`**
    - workspace.xml
- **`testy`**
  - bezpieczeństwo.md
  - **`testcafe`**
    - google_test.js
    - send_notes.js
    - teams_test.js
    - tests.js
    - zoom_test.js
  - test_routes.py
  - test_spotkanie_zdalne.md
  - testy_funkcjonalne.md
  - testy_niefunkcjonalne.md
- .env
- [LICENSE.md](https://github.com/DevStranger/NoteWriter/blob/main/LICENSE.md)
- [README.md](https://github.com/DevStranger/NoteWriter/blob/main/README.md)
- [SECURITY.md](https://github.com/DevStranger/NoteWriter/blob/main/SECURITY.md)
- model.py

---

Aby dowiedzieć się więcej o tym, jak działa aplikacja, jakie technologie zostały użyte, oraz jak ją skonfigurować i uruchomić, zapraszamy do zapoznania się z pełną **[dokumentacją](https://github.com/DevStranger/NoteWriter/tree/main/dokumentacja)**.