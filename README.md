# SUITABLE MCP Documentation

SUITABLE is the MCP server for the ABLE Labs SUITABLE 8-channel liquid handler. An AI assistant uses it to write pipetting protocols in plain language. In this first release it builds a protocol from basic steps and simulates the run; labware and deck selection, rule verification and export to the SUITABLE app are in development. The server also includes a closed-loop colour-matching demonstration.

This page describes the hosted simulator. No instrument is connected to it, so nothing moves in a lab. Every reply starts with `SIMULATOR (no device)`.

## Connect

| Item | Value |
|---|---|
| Server URL | `https://suitable-mcp-sim.ablelabsinc.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.0 with Google (scopes `openid`, `email`) |
| Access | Any Google account with a verified e-mail address. No sign-up or request is needed |

## What you can do

**Build and simulate a protocol**

- `create_protocol`, `add_step`
- `validate_protocol`, `simulate_protocol`
- Step types: `pick_up_tip`, `aspirate`, `dispense`, `mix`, `drop_tip`, `wait`, `move`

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
2. "Create a protocol named demo. Add these steps: pick up tips, aspirate 50 µL, dispense 50 µL, drop tips. Then validate and simulate it."
3. "I want to make teal. Use the loop name teal1. Check whether it is reachable, suggest recipes for round 1, check the round, execute it, then read the plate colours."
4. "Suggest recipes for round 2." The tools propose the next round from the readings.

Give each colour-matching loop a name (letters, digits, `-` and `_`, up to 24 characters), and use a new name when you repeat the test: a loop that already has a round 1 continues at round 2. The server keeps your loops apart from other accounts' loops by that name.

## Limits

**What the simulator is**

- Protocol authoring is basic for now: seven step types, with no labware or deck selection, rule verification or app export. `validate_protocol` checks the shape of a protocol, not the instrument's rules: a step without a location passes.
- Colour readings are a placeholder for now: every well reads as neutral grey (about L 50, a 0, b 0), the reachability check answers "GUIDE UNAVAILABLE" or, once a few wells have been read, "UNREACHABLE", and the loop does not converge. The loop shows the tool flow, not a colour result. A simulated colour-mixing model is planned.
- Passing on the simulator does not make a run safe on a real instrument. The real deck, tips and server checks happen only on the instrument.

**Shared between all accounts**

- One simulated plate and one tip box. `new_plate` and `new_tip_box` change them for everyone.
- One account runs a colour-matching round at a time. Another account may be refused for up to 10 minutes.
- The colour palette and the reachability guide use the readings of all accounts together. Loop names and accounts are not shown.
- `emergency_stop` stops whatever is running, whoever started it.

**Not kept**

- Protocols are not saved. A protocol lives until the server restarts, and anyone who knows its 12-character id can read it. Do not put confidential information in a protocol.

**Per account**

- 2 sessions, 60 requests per minute, 2 calls in progress at a time. Call the tools one at a time; a third call at the same moment is refused and can be repeated.
- Until the server restarts: 20 loop names, 20 protocols, 300 added steps, 100 `check_round`, 40 `execute_round`, 300 `read_plate_colors`. A protocol has at most 50 steps.
- The server takes 16 sessions in total. When they are in use, a new connection gets a 503 answer.

## Changelog

| Date | Change |
|---|---|
| 2026-12-04 | Open to any Google account. 21 tools. The simulator runs a round without approval. Each account's colour-matching loops are kept apart. Per-account limits. Colour readings are a grey placeholder |
| 2026-12-03 | Product tool list (27 tools) and instructions. Replies in English |
| 2026-11-09 | Status page for the colour loop, declarative new-plate and new-tip-box tools |
| 2026-11-05 | Tip-box state and start column, lamp control |
| 2026-10-30 | Hosted simulator opened |

## Support

info@ablelabsinc.com

## Privacy

See [PRIVACY.md](PRIVACY.md).
