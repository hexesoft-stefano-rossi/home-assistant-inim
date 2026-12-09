# Hexesoft Inim Bridge

🇬🇧 English · 🇮🇹 [Italiano](DOCS.it.md)

---

Home Assistant add-on that connects an **Inim Prime** alarm panel
(PR060 / PR120 / PR240 / PR500) to your smart home via MQTT.
You don't need to create any entity by hand: zones, areas, scenarios,
outputs and diagnostics appear automatically in Home Assistant by reading
the configuration directly from the panel.

From Home Assistant you can:
- see in real time which zones (motion sensors, door contacts, tampers)
  are active;
- arm and disarm individual areas by entering your own PIN;
- apply or revert scenarios (e.g. "Night", "Away", "All") by entering
  your own PIN;
- stop the sirens, cancel outgoing phone calls, clear the alarm memory —
  always by entering your own PIN;
- browse the panel event history in the Home Assistant **Logbook** with
  the same level of detail as the official Inim software (event, mask,
  agent, location, category);
- monitor 23 diagnostic states of the panel (power supply, batteries,
  GSM, tampers, faults, radio jamming, etc.).

---

## Index

1. [Prerequisites](#1-prerequisites)
2. [Panel configuration (**important, do this FIRST**)](#2-panel-configuration)
3. [Add-on installation](#3-add-on-installation)
4. [Add-on configuration](#4-add-on-configuration)
5. [What shows up in Home Assistant](#5-what-shows-up-in-home-assistant)
6. [How the PIN works (security model)](#6-how-the-pin-works)
7. [Example dashboard](#7-example-dashboard)
8. [What this add-on does NOT do](#8-what-this-add-on-does-not-do)
9. [Troubleshooting](#9-troubleshooting)
10. [Technical notes for the curious](#10-technical-notes-for-the-curious)

---

## 1. Prerequisites

- An **Inim Prime** panel (PR060 / PR120 / PR240 / PR500), firmware
  3.x or 4.x, connected to your home LAN via its **SmartLAN** board.
- Home Assistant OS or Supervised (other setups work too, but add-on
  installation is simpler on these two).
- The **MQTT** broker installed in Home Assistant. The most common is
  the official **Mosquitto broker** add-on: if you don't have it,
  install it before this one (Settings → Add-ons → add "Mosquitto broker").
- The **Prime/STUDIO** software from Inim (the management tool used to
  program the panel). You need it to create the dedicated user described
  in step 2.
- From the Home Assistant network, the panel must respond on TCP port
  **6004** (Inim SmartLAN standard port). You can verify this with a
  simple `ping` of the panel IP from the Home Assistant host.

Keep these handy before you start:
- IP address of the panel (e.g. `192.168.1.50`);
- **SmartLAN password** (this is NOT a user code — it is a separate
  password that the installer has configured in the Network menu of the
  panel);
- the PINs of the Inim users at home — the real ones that family members
  will use to arm/disarm the alarm from Home Assistant.

---

## 2. Panel configuration

This is the **most important** section of the whole install. The goal
is to create a dedicated user code for the bridge, with **read-only**
permissions on the panel.

### Why a dedicated user?

The add-on needs a user code to authenticate against the panel in order
to read state (which areas are armed, whether there is an alarm, what is
happening in the event log, etc.). This PIN must be written in the
add-on configuration file: it becomes visible to anyone with access to
the Home Assistant files (backups included).

For this reason, since version 1.2.0 the bridge uses a "two-tier"
security model:
- The PIN in the configuration (which we call **system PIN**) has
  **read-only** permissions — it cannot arm, disarm or change anything.
- Every action that changes the alarm state requires the **PIN of a
  real user**, which the user enters at the moment in the Home
  Assistant keypad popup (and which is never stored).

This way, even if the configuration file ends up in the wrong hands,
the PIN inside it cannot do any damage.

### Create the "HA Bridge" code

In the **Prime/STUDIO** software, open your panel project and go to
**Panel → Codes**. Create a new code and configure it like this:

**Main tab**

- **Description**: `HA Bridge` (or any name you prefer).
- **Type**: `User`.
- **Area filter**: unchecked.
- **Fixed-length code**: as you prefer (does not affect the bridge).
- **Areas** (checkboxes on the left with your area names): **check them
  all**. Ticking an area gives this code the right to *read its state*,
  NOT to arm or disarm it. Without the tick, the panel refuses to even
  report that area's state, and the bridge cannot sync it.

**"Permissions detail" tab**

Tick **only these two** entries:
- ✅ **View menu** — essential: without it the panel does not allow
  reading the active scenarios bitmap, and scenarios in Home Assistant
  "turn off" by themselves after a few seconds.
- ✅ **Alarm management menu** — needed to read the alarm memory of
  the areas.

**All the others must remain UNCHECKED**, in particular:
- ⬜ Arm menu
- ⬜ Activations menu
- ⬜ Output control menu
- ⬜ PIN change menu
- ⬜ Keypad setup menu
- ⬜ Voice functions menu
- ⬜ Date/time menu
- ⬜ Phone numbers
- ⬜ Settings
- ⬜ Overtime request
- ⬜ Thermostat
- ⬜ Codes
- ⬜ Timers

**"Output enabling" tab**

All outputs must be **UNCHECKED**. This prevents the "HA Bridge" code
from commanding any output, sirens included.

**"User PIN change" tab**

Set a 4-6 digit numeric PIN, different from the PINs of the real users.
Write this value down: it is what you will put in `inim.pin` in the
add-on configuration (step 4).

**Write to panel**

When done, click `Write` in Prime/STUDIO to push the updated
configuration to the panel.

### Quick check

After creating the code, you can test it on the panel keypad: typing it
should open the user menu with only the "View" entry (and, if you also
ticked Alarm management, "Alarm management"). Nothing else. If you see
more, double-check the permissions.

---

## 3. Add-on installation

In Home Assistant:

1. Go to **Settings → Add-ons → Add-on store**.
2. Top-right menu → **Repositories**, paste the Hexesoft add-on
   repository URL and save.
3. Search for **"Hexesoft Inim"** in the list and click on it.
4. Press **Install**. It may take a few minutes.
5. Do not start it yet: first configure it (step 4).

---

## 4. Add-on configuration

On the **Configuration** tab of the add-on fill in this form:

```yaml
inim:
  host: "192.168.1.50"              # IP of your panel
  port: 6004                         # SmartLAN port, don't change
  password: "your_smartlan_password"
  pin: "1234"                        # PIN of the "HA Bridge" code created in step 2
  connectiontype: "primelan_addon"   # "lan_a_bordo"    = onboard LAN (native, faster)
                                     # "primelan_addon" = PrimeLAN add-on board (default, slower)
                                     # Must match what you chose in
                                     # Prime/STUDIO → Settings → Communication ports
  contactpollinterval: 5             # Seconds between each metadata refresh
  zonepollintervalms: 1000           # Milliseconds between zone polling loops

mqtt:
  host: "core-mosquitto"             # Leave as-is if you use the Mosquitto broker add-on
  port: 1883
  username: ""                       # Empty if MQTT is anonymous
  password: ""                       # Empty if MQTT is anonymous
  basetopic: "inim_bridge"           # MQTT topic prefix, don't change
  discoveryprefix: "homeassistant"

systemsettings:
  loglevel: "info"                   # "debug" only when troubleshooting
```

**Explanation of the fields that actually matter**:

- `inim.host`: the panel IP on the LAN. Find it in the panel installer
  menu or in your router DHCP page.
- `inim.password`: the SmartLAN password, NOT a user code. It is the
  same one the installer set in the panel's *Setup → Network → SmartLAN
  password* menu.
- `inim.pin`: the PIN of the "HA Bridge" code you created in step 2.
  **Not** a real user PIN.
- `inim.contactpollinterval`: seconds between each metadata refresh of
  areas, outputs, diagnostics and new events from the log. 5 seconds
  is a good trade-off. You can use `3` for snappier updates, `10` to
  lighten the load on the panel.
- `inim.zonepollintervalms`: milliseconds of pause between one zone
  polling round (motion sensors, contacts) and the next. The default
  `1000` (1 second) is the recommended value: sensor reactivity stays
  under one second and the panel does not struggle. Do NOT set it to
  `0` (old busy-polling behaviour): it can reset the Inim keypads
  connected to the bus, especially the ones far from the panel where
  the bus voltage is already lower due to line drop.
- `systemsettings.loglevel`: `info` under normal operation. Use `debug`
  only when investigating a problem (produces a lot of log).

After saving, press **Start** in the add-on header. In the **Log** tab
you should see something like:

```
INFO  | HEXE -> INIM | Connected to 192.168.1.50:6004
INFO  | INIM -> HEXE | PanelInfo: PR500 fw 4.07 serial XXXXXXXXXX
INFO  | INIM -> HEXE | Found 152 active zones ...
INFO  | INIM -> HEXE | Found 7 configured areas ...
INFO  | INIM -> HEXE | Found 12 configured scenarios ...
INFO  | MQTT -> HEXE | Connected to broker successfully.
```

If you see authentication errors, double-check `inim.password` (SmartLAN)
and `inim.pin` (HA Bridge code). If you see network timeouts, check the
IP and that port 6004 is reachable.

---

## 5. What shows up in Home Assistant

After the add-on starts, within 10-20 seconds, in **Settings → Devices
& Services → MQTT** you will see several devices appear.

### The "Hexesoft Inim Bridge" device

This is the parent device. Inside you will find:

**Global commands (all require a user PIN)**
- `lock.stop_sirene` — **Stop alarms**: tap the lock, enter your PIN,
  the action runs and the lock "closes" by itself.
- `lock.cancella_telefonate` — **Cancel phone calls**: empties the
  queue of PSTN/GSM calls the panel is trying to make.
- `lock.reset_memoria_allarmi` — **Clear alarm memory**: resets the
  "alarm memory" / "tamper memory" flags on all areas.

**Scenarios (one per On X / Off X pair configured in the panel)**

The scenarios the installer configured in the panel in pairs "On X" +
"Off X" (e.g. "On Night" / "Off Night", "On All" / "Off All") appear
as `lock.hexesoft_inim_bridge_<name>` entities:
- Lock **closed** = scenario applied.
- Lock **open** = scenario reverted.
- Tapping the lock opens the PIN keypad; after you type your user PIN
  the panel runs the scenario and the state updates accordingly.

Example entity ids (the name depends on how you named the scenario in
the panel):
- `lock.hexesoft_inim_bridge_tutto`
- `lock.hexesoft_inim_bridge_notte`
- `lock.hexesoft_inim_bridge_esterno_1`

**Panel event history**
- An `event.evento_centrale` entity that produces a row in the Home
  Assistant **Logbook** for every new event logged by the panel (alarms,
  arm/disarm, scenarios, recognised codes, periodic tests, phone calls,
  faults, etc.), with the same level of detail as the Inim software.

**Diagnostics (23 sensors)**

Under the Bridge device you will find diagnostic sensors organised as:
- *Power supply*: mains voltage, battery voltage, bus voltage, bus
  current, low battery, low wireless battery, mains failure, PSU fault.
- *Communications*: internet connected, internet disappearance event.
  (The GSM/4G module status and the phone line sit on the dedicated
  "Inim Nexus" device, not here anymore.)
- *Tampers / faults*: tamper missing, tamper detach, tamper open,
  wireless sensor missing, radio jamming, radio keypad issue, zone
  fault, siren fault, dusty sensor, service jumper, panel in
  programming mode.

**Bridge-internal diagnostics**
- `sensor.poll_cycle_time` — milliseconds of the last zone polling
  cycle (useful to check that the bridge is responsive).
- `sensor.poll_metadata_time` — milliseconds of the last metadata
  polling cycle (areas, outputs, log, diagnostics).

**Maintenance button**
- `button.rimuovi_tutto` — clears from the MQTT broker every entity
  published by the bridge. Use it only if you need to reinstall from
  scratch or rename the panel. Requires an add-on restart after
  pressing it.

### One device per area

Every area the installer configured in the panel (e.g. "House 1",
"Garage", "Outside 1") becomes an `alarm_control_panel.area_<name>`:
- Requires a PIN **both to arm and to disarm**.
- Shows as available modes *Away (ARM_AWAY)* and, only for the areas
  that the panel programming also marks as "Partial", *Home (ARM_HOME)*.
  Detection is automatic by reading the arming-scenario table: you
  don't need to configure anything by hand.
- The state is one of *Disarmed*, *Away* (Total), *Home* (Partial),
  *Alarm triggered*.

### One device per zone

Every zone (motion sensor, door contact, tamper) becomes a `motion`
`binary_sensor`:
- State *ON* when the zone is "open" or triggered.
- State *OFF* when at rest.
- Sub-second reactivity because the bridge has a dedicated TCP
  connection for zone polling.

Since 1.2.10 the same device also contains a **"Bypass"** `lock`
(under the device Configuration section):

- **Closed lock (LOCKED) = zone included** (shield active, monitored).
- **Open lock (UNLOCKED) = zone bypassed** (ignored in alarm).

Tapping the lock opens the **PIN keypad**: every bypass and every
include requires a code. The bridge forwards that PIN to the panel
without ever substituting the add-on system PIN.

**Who can bypass zones depends on the user permissions in the panel.**
In Inim Prime zone bypassing is a dedicated permission (in the user
card, among the accessible permissions / menus). Typically only the
installer and *master*-type users have it, base users do not. If you
type a PIN of a user WITHOUT that permission, the panel formally
accepts the request but does not apply the bypass: in HA the lock
returns to LOCKED on the next polling cycle. No "generic" HA PIN can
compromise the perimeter: the panel always controls the permissions
of the code used.

The lock state is published by the bridge reading it from the panel's
real-time flag (it is not optimistic), so it stays aligned even when
you bypass/include from the keypad.

> **Upgrade note from 1.2.8/1.2.9**: up to 1.2.9 this feature was
> exposed as a `switch` without PIN. On the first start of 1.2.10 the
> bridge automatically removes the old switches from the HA entity
> registry and republishes the entity as a lock. No manual cleanup is
> needed, but if you had automations acting on
> `switch.esclusione_...` you must rewrite them on
> `lock.esclusione_...` (the new entity_id) and include the user PIN
> in the service call.

### One device per output

Every output (onboard relay, bus outputs) becomes a `switch`:
- You can turn it on/off manually.
- The ON/OFF state mirrors the real panel state.

> **Note**: in the 1.2.0+ security model output switches do NOT require
> a PIN to be commanded, because the add-on does not protect them with
> the keypad. If in your panel some outputs are sensitive (e.g. sirens,
> electric strikes) you can declare an additional bridge code that
> blocks their command, or handle them with a HA automation that asks
> for confirmation.

---

## 6. How the PIN works

Since version 1.2.0 every action that changes the panel state requires
the PIN of a real user, entered at the moment. The PIN **is never
stored** by Home Assistant nor by the add-on: it is intercepted by the
popup, passed to the panel which validates it against its code table,
and then discarded.

**Who types what**

- Arming or disarming an area → PIN popup → type your Inim PIN.
- Applying or reverting a scenario → PIN popup → type your PIN.
- Stop alarms / Cancel phone calls / Clear memory → PIN popup →
  type your PIN.

**Who can do what**

Permissions are controlled by the panel, NOT by Home Assistant. If Mario
has a PIN that can arm House 1 but not the Garage, clicking "Away" on
the Garage will send his PIN and the panel will reject the command
(logged as "wrong code"). The bridge only forwards the PIN; the panel
decides.

Every action is logged in the panel with the **real user's name** (the
owner of the typed PIN), not generically under the bridge name.

**PIN keypad popup in HA**

- For the popup to appear, the area tiles must use the `alarm-modes`
  feature. See the dashboard example in step 7.
- For scenarios and global commands (lock entities) the popup is
  automatic: tapping the lock opens the keypad directly.

---

## 7. Example dashboard

Minimal example of an "Alarm" view with areas, scenarios and panel
commands. Requires Home Assistant 2024.11 or later for the keypad
popup on features.

```yaml
views:
  - title: Alarm
    path: alarm
    type: sections
    icon: mdi:shield-home
    sections:
      - type: grid
        cards:
          - type: heading
            heading: Areas
          - type: tile
            entity: alarm_control_panel.area_casa_1
            name: House 1
            features:
              - type: alarm-modes
                modes:
                  - armed_away
                  - armed_home
          - type: tile
            entity: alarm_control_panel.area_garage
            name: Garage
            features:
              - type: alarm-modes
                modes:
                  - armed_away

      - type: grid
        cards:
          - type: heading
            heading: Scenarios
          - type: tile
            entity: lock.hexesoft_inim_bridge_tutto
            name: All
            icon: mdi:shield-lock
          - type: tile
            entity: lock.hexesoft_inim_bridge_notte
            name: Night
            icon: mdi:weather-night

      - type: grid
        cards:
          - type: heading
            heading: Panel commands
          - type: tile
            entity: lock.stop_sirene
            name: Stop alarms
            icon: mdi:volume-off
            color: red
          - type: tile
            entity: lock.cancella_telefonate
            name: Cancel phone calls
            icon: mdi:phone-off
          - type: tile
            entity: lock.reset_memoria_allarmi
            name: Clear alarm memory
            icon: mdi:bell-off
```

---

## 8. What this add-on does NOT do

- Does not manage Inim thermostats (they exist in Prime panels but are
  outside alarm scope).
- Does not manage proximity keys or RFID contacts as separate entities
  — they are still used to label their events in the history log.
- Does not allow changing PINs, users or panel programming from Home
  Assistant.
- Does not talk to any third-party cloud service (Inim Cloud or others).
  The bridge only talks to your panel on the LAN and to your MQTT
  broker on the LAN.
- Does not require any change to the panel programming beyond creating
  the "HA Bridge" code described in step 2.

---

## 9. Troubleshooting

### The add-on does not start or disconnects

Look at the add-on **Log** tab. The most common errors:

- `Authentication failed` → `inim.password` is wrong. It is the
  SmartLAN password, not a PIN.
- `Timeout` / `host unreachable` → the panel IP is wrong or the panel
  is not reachable. Check with `ping`.
- `Invalid PIN` → the PIN in `config.yaml` is not recognised by the
  panel. Verify that the "HA Bridge" code exists in the panel and that
  the PIN matches.

### I see "Entity not found" in a dashboard

Happens if you changed the entity_id on the dashboard side without
aligning the backend, or if the entity has been removed. Check in
**Settings → Devices & Services → MQTT** which entities the bridge has
actually registered, and update your dashboard YAML accordingly.

### Scenarios "turn off" by themselves after a few seconds

The "HA Bridge" code lacks **read** permissions on active scenarios.
Go back to step 2 and verify that in the code *Permissions* the entry
**"View menu"** is ticked (this entry is mandatory).

### The PIN popup does not appear when I click "Away"

Happens if the tile on your dashboard does not have the `features:
alarm-modes` block or if your Home Assistant version is older than
2024.11 (the keypad popup on feature buttons was introduced in that
version). Fixes:
- update HA to the latest version;
- or, in the dashboard, change `type: tile` to `type: alarm-panel`
  (dedicated card, always visible keypad, but takes more space).

### An action is rejected ("Wrong code" in the log)

Happens when the PIN entered by the user does not have the permissions
for that specific action (e.g. Mario tries to disarm House 3 but that
area is not among his). That policy is decided by the panel, not by
the bridge: to change it, edit the user permissions in Prime/STUDIO.

### I want to reinstall from scratch

Press the `Remove All` button under the Bridge device in Home Assistant
→ wait 5 seconds → restart the add-on. All entities are recreated by
discovery.

---

## 10. Technical notes for the curious

This section is for people who want to get an idea of how the bridge
works. It is not needed to use it.

**Two separate connections to the panel**: the bridge talks to the
panel by opening two distinct network channels. One is reserved for
continuous zone state monitoring (motion sensors, contacts), the other
handles everything else (arm / disarm commands, scenarios, event
reading, diagnostics). Thanks to this split, zone reactivity stays
under one second even while the add-on is doing longer operations on
the other channel.

**Authentication**: every action that changes the panel state (arming,
disarming, applying a scenario, stopping sirens, clearing memory) is
sent together with the PIN of the user that requested it — the one
typed in the Home Assistant keypad popup. The panel is the one that
validates that PIN and decides whether the user has the permission for
that specific action. The PIN in the add-on configuration (the "HA
Bridge" code PIN) is used only for periodic reads (area state, active
scenarios, log events, diagnostics), and cannot change anything — for
this reason we recommend creating it as a read-only service account
(see step 2).

**Automatic reconnection**: all connections (to the panel and to the
MQTT broker) have automatic reconnection with increasing retry
intervals. If the panel becomes temporarily unreachable — because the
installer is updating its programming, because it is rebooting after
an update or for a network issue — the bridge waits and retries until
it comes back, without any intervention on your side. If the MQTT
broker drops, all entities published by the bridge show as
"unavailable" in Home Assistant; they become available again on
reconnection.

---

## Support

For problems not solved by step 9: open an issue in the add-on
repository attaching the relevant lines from the **Log** tab. If you
are reporting a behaviour bug, set `systemsettings.loglevel: debug`
for a few minutes before capturing the log — it contains much more
diagnostic detail.
