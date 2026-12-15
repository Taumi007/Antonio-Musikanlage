# Musikanlage – Projektkontext für Claude

Home-Assistant-Custom-Integration (Domain `musikanlage`, Panel „Musikanlage“) für die Musikanlage eines Restaurants:
Sonos-Lautsprecher + zwei Behringer X Air XR12. Ziel: jede Quelle sicher auf jede Zone schalten, **ohne
Lautstärkesprünge**, mit Dashboard, Flussdiagramm, Schnellaktionen und Kalibrierung.
Sprache mit dem Nutzer: Deutsch.

## Regeln (vom Nutzer festgelegt)
- **Restaurant-HA ist Produktivbetrieb.** Vor JEDEM Eingriff, der den Betrieb stören könnte (Quelle umschalten,
  Gruppen, Fader, Szenen, Licht, Neustart, Integrationen/Optionen ändern) fragen. Nicht einfach neu starten.
  Der MCP-Zugang zum Restaurant ist bisher nur lesend gedacht.
- **Test-HA „Taumihause“ (privat):** Im Schlafzimmer darf jederzeit geschaltet werden:
  `media_player.schlafzimmer_sonos` (Arc, Ersatz für den Restaurant-Amp mit HDMI),
  `media_player.schlafzimmer_sonos_vorne` (Era 100 mit Analog-Adapter, Ersatz für die Bar-Five),
  `media_player.sonos_roam_sl` (Roam SL, Ersatz für den Move 2 / WLAN). Andere Geräte dort nicht anfassen.
  Lautstärken im Test niedrig halten (≤ 0.30). Neustarts von Taumihause zum Laden neuer Versionen waren bisher ok;
  wenn jemand gerade selbst abspielt, nicht dazwischenfunken.
- Feste Wartezeiten in Abläufen vermeiden: auf Rückmeldung der Geräte warten.
- Commits/Push nur auf Wunsch bzw. nach Absprache; das Repo ist **öffentlich** – keine URLs, Tokens, E-Mails.

## Anlage im Restaurant (Echtsystem)
| Zone | Entity | Gerät | Hinweis |
|---|---|---|---|
| Restaurant | `media_player.restaurant_sonos` | Amp `RINCON_74CA60469D4101400` | Mixer Restaurant → Analog-Toslink → Sonos-Toslink-HDMI-Adapter → HDMI (niedrige Latenz) |
| Bar | `media_player.bar_sonos` | Stereopaar 2× Five | Mixer Bar → Line-In des **linken** Five `RINCON_347E5CDE515001400`; die HA-Entity gehört zum **rechten** (`…515401400`) → `uid`-Override am Eingang |
| Zimmer 1 | `media_player.zimmer_1_sonos` | Era 100 | spielt meist wie die Bar, nur leise |
| Garten / mobil | `media_player.move_2` | Move 2 (WLAN) | erhöht Gruppenlatenz; nur ohne Mikro; mal im Restaurant, mal in der Bar |

Mixer (Integration `ha_behringer_mixer`, Entities `number.<prefix>_channel_<n>_fader`, 0..100 = Fader-Position):
- Restaurant `restaurant_mixer`: 1 Mic, 3/4 Ext-Mixer, 5/6 PC, 7/8 AUX1, 9/10 AUX2, 11/12 AUX3
- Bar `xr12w_12_8d_13`: 1 Mic, 3/4 Ext, 5/6 PC, 7/8 DJ, 9/10 AUX, 11/12 TV
- Ducking läuft **im Mixer per Sidechain** – die Integration fasst Dynamics nicht an.
- Bisherige Logik: Sonos auf ~75–80 bei Mixer-Quelle, Mixer regelt; Webradio mit eigenen Lautstärken
  (Zahlen-Helper `input_number.*_lautstarke_*`). Alle Startwerte stehen in `examples/antonio.yaml`.

## Am echten Gerät gemessen / herausgefunden
- HDMI-Eingang (`x-sonos-htastream:<UID>:spdif`) kann **nur das HDMI-Gerät selbst** starten; andere Player
  lehnen ihn ab (UPnP 402). Andere bekommen ihn, indem sie danach **seiner Gruppe beitreten**.
- Latenz (Apple-TV-Mitsing-Messung): Arc solo 116 ms, **als Gruppenleiter weiterhin 116 ms**; Mitglieder ~159 ms
  (+~43 ms) und untereinander synchron → Restaurant-HDMI als Gruppenleiter mit Bar/Zimmer 1 ist ok fürs Mikro.
- Line-In: ~75 ms Sonos-Puffer; ein Sonos kann seinen Line-In weitergeben, während er selbst etwas anderes spielt.
- Era meldet Line-In als `x-rincon-stream:<UID>:0` (Suffix), Restaurant ohne → Vergleich über `stream_key()`.
- Pause an einem Gruppenmitglied pausiert die ganze Gruppe → erst aus fremden Gruppen lösen, dann pausieren.
- TV/HDMI-Eingang lässt sich nicht pausieren (bleibt „playing“) → auf Lautstärke 0 halten bis neuer Stream läuft.

## Code-Aufbau (`custom_components/musikanlage/`)
- `model.py` Route/Zone/Interface + `validate_route` (HDMI nur mit eigenem Gerät, WLAN-Zonen nicht mit Mikro)
- `planner.py` reine Logik: Route → Stufen von Schritten. Sicherheitsregeln: Mixer auf −∞ bevor Sonos umschaltet,
  Radio startet bei 0 und fadet hoch, 80er-Lautstärke nur bei Stille, geteilter Mixer → Sonos statt Mixer faden,
  laufende Ziel-Streams bleiben in ihrer Gruppe.
- `drivers.py` Sonos über HA-`media_player`-Dienste, Mixer virtuell oder über Behringer-Entities (dB-Rampen)
- `feedback.py` `wait_for_state` (Bestätigung statt Delay; Timeout nur als Sicherheitsnetz)
- `router.py` Ausführung mit Lock, Notfall-Leise, Lautstärke-Wächter, Schnellaktionen, „folgt Access Point“ (UniFi)
- `topology.py` YAML/Dict → Modell (Mixer, Eingänge inkl. `uid`, Zonen inkl. `name`/`area`/`follow_ap`,
  Favoriten, `quick_actions`, `max_radio_volume`)
- `xair.py` X-Air-Faderkurve Position↔dB; `sonos_uri.py` RINCON-URIs
- `websocket.py` `musikanlage/get|validate|save|quick_action|follow`; `__init__.py` Dienste `route|plan|stop`
- `sensor.py` `sensor.musikanlage_route` (Graph, Status); `panel.py` Panel mit Hash-Pfad gegen Browser-Cache
- `frontend/` Panel im Stil von „Stromnetz“ (Repo `Taumi007/ha-power-tree`): Tabs Dashboard / Routen
  (Flussdiagramm + Seitenpanel) / Einstellungen (Schnellaktionen, Geräte, Kalibrierung mit Handy-Mikro, Rohdaten)
- Topologie liegt in den Optionen des Config-Entry (YAML-Text); Speichern im Panel lädt den Entry neu.

## Entwickeln, testen, ausrollen
- Reine Logik: `python3 -m pytest tests/test_*.py`
- Mit HA-Kern: venv mit `pytest-homeassistant-custom-component` + passendem `home-assistant-frontend`, dann `pytest`
- Panel ohne HA: `python3 -m http.server` im Repo, `tests/harness/index.html` öffnen (Playwright-Screenshots)
- Ausrollen auf Taumihause: pushen → Marketplace `update_information` + `download` für
  `Taumi007/Antonio-Musikanlage` (Marketplace-ID `1464626863`) → HA-Neustart. Taumihause-Entry der Musikanlage:
  `01M7TRKJHXB00BT1TX9SS1A3D4` (Testtopologie Arc/Era/Roam, virtueller Mixer `test`, 5 Schnellaktionen).
- Restaurant: noch **nicht** installiert. Topologie fürs Echtsystem: `examples/antonio.yaml` (geprüft, alle
  Schnellaktionen planbar). Braucht mind. Version 0.3.1 (Stereo-Paar-`uid`).

## Stand (Repo-Version 0.3.1)
- Taumihause läuft 0.3.0 (Commit f38053d); 0.3.1 (uid-Override + Restaurant-Topologie) noch nicht dort installiert.
- UniFi auf Taumihause: Arc/Era/Roam per `client_source` ergänzt; Era erscheint als
  `device_tracker.schlafzimmer_sonos_vl` am `Schlafzimmer AP`, die Roam taucht (noch) nicht auf.
- Restaurant: UniFi-**Network**-Integration fehlt (nur UniFi Connect/Protect) → `follow_ap` für den Move 2 erst danach.

## Offen / nächste Schritte
- Restaurant-Rollout mit dem Nutzer (Installation macht er bzw. nach ausdrücklicher Freigabe).
- Durchsage abbilden (bisher Skripte mit Mixer-Szene „MIC1“ = Snapshot 10, danach letzte Szene zurück).
- `follow_ap` mit der Roam testen, sobald sie in UniFi erscheint.
- Offene Frage an den Nutzer: WLAN-Zonen in HDMI-Gruppen trotz Mikro erlauben? (Messung spricht dafür; derzeit
  Regel „WLAN nie mit Mikro“.)
- Kalibrierungs-Assistent automatisieren (Testsignal abspielen, Zone für Zone messen).
- Optional direkte OSC-Anbindung des XR12 (Meter, Sidechain an/aus), Szenen/Presets speichern.
- Separat (eigene Integration, nicht hier): Digital Signage auf 6 Samsung-TVs mit UniFi DisplayCast
  (Produkte/Preise, Party-Kamerastream); spricht nur über HA mit der Musikanlage.

## Analyse der bestehenden Restaurant-Konfiguration (Kurzfassung)
- Genutzt übers Dashboard: `sonos_musik_von_bar_wiedergeben`, `sonos_musik_von_restaurant_wiedergeben`,
  `sonos_radio_wiedergeben`, `sonos_uberall_restaurantbetrieb`, `sonos_durchsage_starten/_stoppen`,
  Bar/Restaurant öffnen/schließen. Unterskripte: `sonos_lautstarke_einstellen`, `sonos_eingang_wiedergeben`,
  `*_mixer_lautstarke_faden`, `*_mixer_snapshot_wahlen`, `*_letzte_szene_wiederherstellen`.
- Tot: `event_mit_mikro_und_musik_vom_theke_pc`, `sonos_szene_restaurantbetrieb`, `sonos_*_gruppieren_zu_uberall`,
  `sonos_lautstarke_einstellen_bar_zimmer_1_normal`, `benachrichtigung_*`.
- Bekannte Schwächen dort: Durchsage ohne Lautstärke-Preset, `bar_offnen` fadet Mixer vor dem Umschalten,
  `bar_ipad_vorbereiten_fur_airplay` übergibt Player als String, Sonos-Alarm 10:45 parallel zur Automation.
  (Hue-Dimmer-Fehler hat der Nutzer bereits behoben.)
