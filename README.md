# D&D Master Companion — Desktop App

Un'applicazione desktop Python per supportare il **Dungeon Master** durante le sessioni di gioco
Dungeons & Dragons in presenza, con supporto multi-schermo e gestione delle mappe via nebbia di guerra.

---

## Obiettivo

Fornire al DM un'interfaccia locale (no server, no cloud) per:

- Gestire le risorse di campagna (mappe, PNG/JPEG/WebP)
- Mostrare le mappe ai giocatori su un secondo schermo con **fog of war**
- Rivelare progressivamente la mappa cancellando la nebbia con un pennello/gomma
- Espandere le funzionalità tramite **moduli opzionali** in futuro

---

## Funzionalità Pianificate (v1.0)

### Menu principale
| Voce | Descrizione |
|------|-------------|
| **Importa Mappe** | Seleziona immagini dal filesystem e le aggiunge alla libreria locale |
| **View Maps** | Galleria di tutte le mappe importate con anteprima |

### Visualizzazione mappa
- Doppia finestra sincronizzata:
  - **Schermata Master** (monitor principale): mappa originale + controlli pennello
  - **Schermata Giocatori** (monitor secondario): mappa coperta da fog of war
- Il master dipinge con un pennello su Schermata Master → la nebbia si cancella in tempo reale su Schermata Giocatori
- Supporto zoom/pan sulla schermata master
- Salvataggio dello stato della nebbia per ogni mappa

---

## Stack Tecnologico

| Layer | Tecnologia | Motivazione |
|-------|-----------|-------------|
| GUI Framework | **PySide6 (Qt 6)** | Multi-schermo nativo, QPainter per fog, segnali/slot per sync |
| Gestione dati | **SQLite + SQLAlchemy** | DB locale leggero, nessun server necessario |
| Immagini | **Pillow (PIL)** | Import, resize, conversione formati |
| Config | **TOML / JSON** | Salvataggio percorsi, preferenze |
| Packaging | **PyInstaller** | Distribuire come .exe / .app |

---

## Architettura del Progetto

```
d-d-app/
├── main.py                     # Entry point
├── app/
│   ├── core/
│   │   ├── config.py           # Configurazione globale (percorsi, impostazioni)
│   │   ├── map_manager.py      # CRUD mappe: import, list, delete, load
│   │   ├── fog_engine.py       # Logica fog of war (bitmap maschera, pennello)
│   │   └── module_loader.py    # Loader dinamico dei moduli opzionali
│   ├── ui/
│   │   ├── main_window.py      # Finestra principale con menu laterale
│   │   ├── map_browser.py      # Galleria mappe (QListWidget / QGridLayout)
│   │   ├── master_view.py      # Canvas master con overlay pennello
│   │   └── player_view.py      # Finestra secondaria (secondo schermo)
│   ├── modules/                # Moduli opzionali (plugin)
│   │   └── __init__.py
│   └── assets/
│       ├── icons/
│       └── styles/
│           └── dark_theme.qss
├── data/
│   ├── maps/                   # Mappe importate (copie locali)
│   └── fog_states/             # Maschere nebbia salvate per mappa (.png alpha)
├── requirements.txt
└── README.md
```

---

## Flusso Applicativo

```
Avvio app
  └── MainWindow
        ├── [Importa Mappe] → FileDialog → MapManager.import() → copia in data/maps/
        └── [View Maps]     → MapBrowser (griglia anteprime)
                                  └── Click mappa → MasterView + PlayerView
                                        ├── MasterView: mappa originale + layer pennello
                                        └── PlayerView: mappa + FogLayer (bitmap alpha)
                                              └── Pennello su MasterView → FogEngine.erase()
                                                    └── aggiorna PlayerView in tempo reale
```

---

## Moduli Futuri Suggeriti

Di seguito una roadmap di funzionalità che possono essere sviluppate come **moduli indipendenti**,
attivabili/disattivabili senza modificare il core dell'app:

### 🎲 Combat Tracker
- Gestione dell'ordine di iniziativa
- Traccia HP, stati (avvelenato, stordito, ecc.) per ogni combattente
- Timer per i turni

### 🗂️ Gestore Schede Personaggio
- Visualizzazione/modifica schede personaggio in formato JSON o PDF
- Import da D&D Beyond via export JSON
- Calcolo automatico bonus, tiri salvezza, attacchi

### 🔊 Soundscape / Jukebox
- Riproduzione di playlist ambientali (foresta, dungeon, taverna…)
- Integrazione con Syrinscape o cartelle locali di audio
- Fade automatico al cambio scena

### 📖 Compendio (Spell / Monster / Item)
- Database locale di mostri, incantesimi, oggetti (SRD 5.1 open license)
- Ricerca rapida durante la sessione
- Drag & drop sul combat tracker

### ⏱️ Timer di Sessione / Round
- Cronometro sessione visibile al master
- Contatore round per combat encounter

### 🌍 World Map con Punti di Interesse
- Mappa mondiale con pin interattivi (città, dungeon, eventi)
- Note testuali per ogni punto
- Possibile export in PDF

### 📝 Note & Lore Manager
- Editor markdown per note del DM
- Tag per campagna / sessione / PNG
- Ricerca full-text

### 🖼️ Encounter Builder con Token
- Posizionamento token su griglia hex/square
- Collegamento al combat tracker
- Sincronizzazione con schermata giocatori

### 🔒 Fog of War Avanzata
- Forme predefinite di rivelazione (cerchio, cono, linea)
- Rivelazione condizionale (es. solo quando un personaggio è adiacente)
- Livelli di visibilità (buio totale, penombra, luce)

---

## Come Contribuire / Sviluppare

1. Clona il repo
2. Crea un venv: `python -m venv .venv && .venv\Scripts\activate`
3. Installa dipendenze: `pip install -r requirements.txt`
4. Avvia: `python main.py`

Per aggiungere un modulo:
1. Crea una cartella in `app/modules/<nome_modulo>/`
2. Implementa la classe `Module` con metodo `register(main_window)`
3. Il `module_loader.py` la rileverà e caricherà automaticamente

---

## Licenza

MIT — uso personale e non commerciale consigliato se si usano risorse grafiche di terze parti.
