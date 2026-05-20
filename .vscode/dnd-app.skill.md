# SKILL: D&D Master Companion App

## Scopo
Questa skill guida lo sviluppo dell'applicazione desktop **D&D Master Companion** — un tool
Python/PySide6 per Dungeon Master che gestisce mappe, fog of war e risorse di campagna in presenza.

---

## Stato Corrente del Progetto

### Fase: Scaffolding iniziale
- [x] README con specifiche e roadmap
- [ ] Struttura cartelle e file base
- [ ] Schermata principale con menu laterale
- [ ] Map Manager (import/list/delete)
- [ ] Map Browser (galleria)
- [ ] Master View (canvas con pennello fog)
- [ ] Player View (secondo schermo)
- [ ] FogEngine (logica bitmap maschera)
- [ ] Salvataggio stato nebbia

---

## Stack Tecnico

| Componente | Libreria | Note |
|---|---|---|
| GUI | PySide6 (Qt 6) | `pip install PySide6` |
| Immagini | Pillow | `pip install Pillow` |
| DB locale | SQLite (stdlib) + SQLAlchemy | `pip install SQLAlchemy` |
| Config | `tomllib` (stdlib 3.11+) | file `config.toml` |
| Packaging | PyInstaller | solo per distribuzione |

---

## Struttura File del Progetto

```
d-d-app/
├── main.py
├── app/
│   ├── core/
│   │   ├── config.py
│   │   ├── map_manager.py
│   │   ├── fog_engine.py
│   │   └── module_loader.py
│   ├── ui/
│   │   ├── main_window.py
│   │   ├── map_browser.py
│   │   ├── master_view.py
│   │   └── player_view.py
│   ├── modules/
│   │   └── __init__.py
│   └── assets/
│       ├── icons/
│       └── styles/dark_theme.qss
├── data/
│   ├── maps/
│   └── fog_states/
├── requirements.txt
└── README.md
```

---

## Architettura Frontend (UI)

### Framework: PySide6
- `QMainWindow` come finestra principale
- `QStackedWidget` per il cambio di pagina (menu → galleria → vista mappa)
- `QGraphicsScene` + `QGraphicsView` per il canvas mappa con zoom/pan
- `QScreen` per rilevare il secondo monitor e aprire `PlayerView` su di esso

### Finestre principali

#### MainWindow (`ui/main_window.py`)
- Menu laterale con `QListWidget` o pulsanti `QPushButton`
- Area centrale con `QStackedWidget`
- Slot collegati ai moduli tramite `module_loader`

#### MapBrowser (`ui/map_browser.py`)
- `QScrollArea` + griglia di `QLabel` con anteprima
- Click → emette segnale `map_selected(map_id)`

#### MasterView (`ui/master_view.py`)
- `QGraphicsView` con la mappa originale
- Overlay `QGraphicsPixmapItem` per il pennello (cursore personalizzato)
- Cattura eventi mouse (`mouseMoveEvent`, `mousePressEvent`) → invia coordinate a `FogEngine`
- Ha riferimento a `PlayerView` e la aggiorna via segnale

#### PlayerView (`ui/player_view.py`)
- `QWindow` / `QWidget` fullscreen sul secondo monitor (`QScreen`)
- `QLabel` o `QGraphicsView` che mostra l'immagine composita: mappa + maschera fog
- Riceve aggiornamenti asincroni tramite `Signal`

---

## Architettura Backend (Core)

### MapManager (`core/map_manager.py`)
```python
class MapManager:
    def import_map(self, source_path: str) -> Map
    def list_maps(self) -> list[Map]
    def delete_map(self, map_id: int) -> None
    def get_map_path(self, map_id: int) -> str
```
- Copia l'immagine in `data/maps/`
- Salva metadata in SQLite (id, nome, path, data import, dimensioni)
- Genera thumbnail per il browser

### FogEngine (`core/fog_engine.py`)
```python
class FogEngine:
    def load(self, map_id: int) -> None        # carica/crea maschera alpha
    def erase(self, x, y, radius, hardness)    # cancella nebbia nella mappa alpha
    def render(self) -> QImage                 # compone mappa + fog per PlayerView
    def save(self, map_id: int) -> None        # salva maschera su disco
    def reset(self) -> None                    # ripristina fog completo
```
- Maschera fog = immagine RGBA (canale alpha) salvata come PNG in `data/fog_states/`
- `erase()` usa un pennello Gaussian su Pillow → aggiorna QImage in memoria
- Sincronizzazione con PlayerView tramite `Qt Signal`

### ModuleLoader (`core/module_loader.py`)
- Scansiona `app/modules/` cercando pacchetti con classe `Module`
- Ogni modulo espone: `name`, `icon`, `register(main_window)`
- Aggiunge voci al menu principale in modo dinamico

### Config (`core/config.py`)
```python
APP_DIR = Path(__file__).parent.parent.parent
DATA_DIR = APP_DIR / "data"
MAPS_DIR = DATA_DIR / "maps"
FOG_DIR  = DATA_DIR / "fog_states"
DB_PATH  = DATA_DIR / "app.db"
```

---

## Pattern Chiave: Fog of War

1. All'apertura di una mappa, `FogEngine.load()` crea/carica una maschera PNG (tutto nero = fog)
2. `MasterView` cattura `mouseMoveEvent` con tasto sinistro premuto
3. Converte coordinate viewport → coordinate immagine (considerando zoom/pan)
4. Chiama `FogEngine.erase(x, y, radius)` → Pillow disegna cerchio bianco/trasparente sulla maschera
5. `FogEngine.render()` compone la mappa originale con la maschera (multiply/alpha blend)
6. Emette segnale `fog_updated(QPixmap)` → `PlayerView` aggiorna il display
7. Al chiusura della mappa, `FogEngine.save()` persiste la maschera

---

## Pattern Chiave: Doppio Schermo

```python
screens = QApplication.screens()
if len(screens) > 1:
    player_screen = screens[1]
    player_view.setScreen(player_screen)
    player_view.move(player_screen.geometry().topLeft())
    player_view.showFullScreen()
```

---

## Moduli Futuri (Roadmap)

Vedi README.md per la lista completa. Priorità suggerita:
1. **Combat Tracker** — alto impatto, bassa complessità
2. **Soundscape Jukebox** — migliora l'atmosfera, indipendente da altri moduli
3. **Compendio SRD** — richiede dataset open (5e-database o simili)
4. **Encounter Builder con token** — high complexity, high value

---

## Convenzioni di Sviluppo

- Python 3.11+
- Type hints ovunque
- Segnali PySide6 per la comunicazione tra componenti (no callback diretti)
- Stile: dark theme QSS (`assets/styles/dark_theme.qss`)
- Test: `pytest` per la logica core (FogEngine, MapManager)
- I moduli NON devono importare da altri moduli (dipendenze solo su `core`)

---

## Comandi Utili

```bash
# Setup
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

# Run
python main.py

# Test
pytest tests/

# Package
pyinstaller --onefile --windowed main.py
```

---

## Aggiornamenti Skill

Aggiorna questo file ad ogni sessione di sviluppo:
- Segna le task completate nella sezione "Stato Corrente"
- Aggiungi nuove sezioni per moduli implementati
- Documenta decisioni architetturali rilevanti
