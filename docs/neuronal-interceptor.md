# Neuronal Interceptor — the room-intensity agent

The second axis of the system is produced by a **scene-analysis agent** ("neuronal
interceptor"): an LLM agent that reads its configuration through the neuronal
interceptor layer, analyses the current room situation, and reports the
**room intensity** — a value between 0 and 100 — via `sensor_report("room_intensity", x)`.

## Inputs (signals it may combine)

- current music and genre
- playback volume
- projector (beamer) active
- currently playing media
- PC state (on / mostly off)
- user presence in bed
- any further hints about the current scene

## Scene recognition

The agent recognises scenes from signal combinations. Example — *cinema*:

- user is lying in bed
- projector is active
- PC is mostly off

→ high media focus, moderate intensity; the agent describes the room's current
state as one number plus (optionally) a scene label in its own log.

The exact scoring definition is intentionally open and will be refined later;
the contract is only: **0 = silent/idle room, 100 = maximum intensity**, report
raw observations and let user-db's smoothing produce the stable sensor.

## Hotpath

Der Hotpath ist cortex `~/cortex/gateway.py` `NeuralInterceptorLayer` (Permission Layer INTERCEPTOR): Slot-Events gehen per `coord:to_interceptor` an den Perception Judge, ohne Antwort bis `INTERCEPTOR_JUDGE_DEADLINE_S` laufen sie als `fallback_apply` weiter.

## Raumintensität (Implementierung)

Der frühere Daemon `daemon/room_intensity.py` im neural-Repo (`neural-room-intensity.service`) ist retired (inactive seit 2026-09-07). Die **Raumintensität 0-100** berechnet cortex deterministisch in `~/cortex/perception/__init__.py` `check_room_intensity` (MB-577, alle 60 s aus `~/cortex/engine.py`, Normierung bei `ROOM_INTENSITY_REFERENCE` in `~/cortex/perception/room_intensity.py`) und schreibt sie direkt in das Head-Feld `tag:user_db.room_intensity` (Entity `sensor.user_db_room_intensity`) — ohne `sensor_report` an die user-db; `check_user_db_sensors()` überspringt `room_intensity` aus `state.json`.

## Combining both axes

The interceptor additionally reads the current stress level
(`sensor_read("stress")`, produced by the watchdog agent). The freely
definable curve in `config.json` maps stress → target room intensity;
`state_get` returns `target` and `delta`. A positive delta means the room is
more intense than the user's stress level calls for — the hook for later
smart-home interactions.

## The weekly protocol (SOLL)

The interceptor executes a **weekly protocol**: a human-editable markdown file
in the data directory (`$USER_DB_DIR/wochen-protokoll.md`, outside this repo)
that describes 1:1 what the home is supposed to switch over the week (lights,
music, projector, motion scenes, per weekday and time) plus the target room
intensity per time window. The interceptor compares the live state against
this protocol — effective target = min(time baseline, curve(stress)) — and
raises an intervention request when reality diverges. Top-level behaviour
changes are made by editing the protocol text; the underlying automation
configs are then brought in line, never the other way around. A periodically
written observation log (the watchdog's tracking files) is the IST counterpart
for a future SOLL/IST weekly diff.
