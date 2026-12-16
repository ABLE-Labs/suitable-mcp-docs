# SUITABLE MCP Documentation

[SUITABLE](/SUITABLE) · [NOTABLE](/NOTABLE) · [Privacy](/PRIVACY)

SUITABLE is the MCP server for the ABLE Labs SUITABLE 8-channel liquid handler. An AI assistant uses it to write pipetting protocols in plain language. It writes a protocol in the SUITABLE app's step model, looks up labware and tip types in a catalogue, checks the protocol against the app's rules, dry-runs it and exports it as a file the SUITABLE app can import. The server also includes a closed-loop colour-matching demonstration.

This page describes the hosted simulator. No instrument is connected to it, so nothing moves in a lab. Every reply starts with `SIMULATOR (no device)`.

For the NOTABLE simulator, see [NOTABLE.md](NOTABLE.md).

## Connect

| Item | Value |
|---|---|
| Server URL | `https://suitable-mcp-sim.ablelabsinc.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.0 with Google (scopes `openid`, `email`) |
| Access | Any Google account with a verified e-mail address. No sign-up or request is needed |

## What you can do

26 tools.

**Write and look up protocols**

- `list_labware`, `get_labware`, `list_tip_types`: the catalogue. They give the keys you use on the deck.
- `create_protocol`: starts a protocol with its deck (slots `1` to `24`, one labware key per slot).
- `add_step`: adds one step.
- Step types: `transfer`, `mix`, `pause`, `pick_up_tip`, `aspirate`, `dispense`, `drop_tip`, `wait`, `move`.
- Name where a step works. `pick_up_tip`, `aspirate`, `dispense` and a `mix` without `wellMappings` need a deck and a well. `move` needs a deck. `wait`, `drop_tip` and `pause` need no location.

**Check and export**

- `validate_protocol`: checks each step. A step without its location is refused.
- `verify_protocol`: judges the whole protocol against the app's rules. The label it returns is the only verification text. No label means the protocol is not verified. A protocol with low-level steps gets no label.
- `simulate_protocol`: dry-runs the protocol.
- `export_app_protocol`: returns a labelled protocol as the SUITABLE app's import file (JSON in the reply).

**Colour-matching loop (demonstration)**

- `show_color_palette`, `check_target_reachability`: choose a target colour and see whether the inks can reach it
- `suggest_recipes`: proposes dye recipes for the next round
- `check_round`: checks a round against the limits before it runs
- `execute_round`: runs the round on the simulator, without approval (see below)
- `read_plate_colors`: returns the colour of each well and its distance to the target
- `show_run_report`, `show_color_swatches`: results of a loop

**Status and records**

- `device_health`, `get_robot_status`, `get_run_status`, `tip_rack_status`
- `new_plate`, `new_tip_box`: declare a fresh plate or tip box

**Stop**

- `stop_run`, `pause_run`, `emergency_stop` are always available

## Approval

This server is a simulator, so `execute_round` runs without approval. Nothing moves.

On a real instrument, tools that move it do not run on the AI assistant's request alone: a person on site approves each round on a separate page. The instrument-connected server is a separate service and is not part of this listing.

## Try it

1. "Check the device status."
2. "Create a SUITABLE protocol named transfer1 with this deck: slot 1 ablelabs_tip_box_200, slot 2 nest_12_reservoir_360102, slot 3 96Well0.2mL_SPL_30096. Add one transfer step: 50 uL from reservoir well A1 into plate column 1 (wells A1 to H1), tip type 200, fresh tips every time. Then validate the protocol, verify it, simulate it, and export it as the SUITABLE app's import file."
3. "I want to make the colour #81DBA0. Use the loop name demo1. Check whether it is reachable, suggest recipes for round 1, check the round, execute it, then read the plate colours. Then continue with round 2 and stop when the tools say STOP. If a round says a plate column is already used, run it again in one of the unused columns the reply names. If a tool says the plate or the tips have run out, declare a new one with new_plate or new_tip_box."
4. "Show the run report for demo1."

Give each colour-matching loop a name (letters, digits, `-` and `_`, up to 24 characters), and use a new name when you repeat the test: a loop that already has a round 1 continues at round 2. The server keeps your loops apart from other accounts' loops by that name.

The simulated plate is shared by all accounts. If a round says a plate column is already used, use one of the unused columns the reply names. For the colour loop, give the target as a hex colour such as `#81DBA0`: a preset colour name may be judged BORDERLINE or UNREACHABLE.

## Limits

**What the simulator is**

- Protocols are written, judged and exported on the server. The export is a file for the SUITABLE app. A step the app cannot take, such as per-mapping advanced settings, is not accepted here.
- Colour readings are values of a virtual mixing model with placeholder dye coefficients. They are not measurements of real dyes. The loop can converge: in one test on 11 December 2026 the target `#81DBA0` converged in round 2, with a best colour difference (dE2000) of 0.44 against a tolerance of 2.
- Passing on the simulator does not make a run safe on a real instrument. The real deck, tips and server checks happen only on the instrument.

**Shared between all accounts**

- One simulated plate and one tip box. `new_plate` and `new_tip_box` change them for everyone.
- One account at a time runs the colour-matching loop, until its session ends or 10 minutes after its last call. Meanwhile `check_round`, `execute_round`, `read_plate_colors`, `new_plate` and `new_tip_box` answer REJECTED for other accounts. The stop tools always work.
- The colour palette and the reachability guide use the readings of all accounts together. Loop names and accounts are not shown.
- `emergency_stop` stops whatever is running, whoever started it.

**Not kept**

- Protocols are not saved to a file. A protocol lives in memory until the server restarts.
- A shortened copy of each `create_protocol` and `add_step` request (steps, wells, volumes, names; long text and long lists are cut) is written to a command log on the server disk. See [PRIVACY.md](PRIVACY.md).
- A protocol belongs to the account that created it. Another account's protocol id answers like an unknown one.
- Do not put confidential information in a protocol.

**Per account**

- 2 sessions, 60 requests per minute, 2 calls in progress at a time. Call the tools one at a time; a third call at the same moment is refused and can be repeated.
- Until the server restarts: 20 loop names, 20 protocols, 250 `add_step` calls, 300 `verify_protocol`, `simulate_protocol` and `export_app_protocol` calls together, 100 `check_round`, 40 `execute_round`, 300 `read_plate_colors`.
- A protocol has at most 50 steps. A `transfer` or `mix` step has at most 40 mappings.
- The server takes 16 sessions in total. When they are in use, a new connection gets a 503 answer.

## Changelog

| Date | Change |
|---|---|
| 2026-12-09 | 26 tools. Protocols are written in the SUITABLE app's step model, with a labware and tip catalogue (`list_labware`, `get_labware`, `list_tip_types`), rule verification (`verify_protocol`) and export as an app import file (`export_app_protocol`). Nine step types. A step without its location is refused. A protocol belongs to the account that created it. Colour readings come from a virtual mixing model, and the loop can converge |
| 2026-12-04 | Open to any Google account. 21 tools. The simulator runs a round without approval. Each account's colour-matching loops are kept apart. Per-account limits. Colour readings are a grey placeholder |
| 2026-12-03 | Product tool list (27 tools) and instructions. Replies in English |
| 2026-11-09 | Status page for the colour loop, declarative new-plate and new-tip-box tools |
| 2026-11-05 | Tip-box state and start column, lamp control |
| 2026-10-30 | Hosted simulator opened |

## Support

info@ablelabsinc.com

## Privacy

See [PRIVACY.md](PRIVACY.md).
