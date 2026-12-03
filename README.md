# SUITABLE MCP Documentation

SUITABLE is the MCP server for the ABLE Labs SUITABLE 8-channel liquid handler. An AI assistant uses it to design liquid-handling protocols, check them against the instrument's rules, simulate them, and run a closed-loop colour-matching workflow.

This page describes the hosted simulator. No instrument is connected to it, so nothing moves in a lab. Every reply starts with `SIMULATOR (no device)`.

## Connect

| Item | Value |
|---|---|
| Server URL | `https://suitable-mcp-sim.ablelabsinc.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.0 with Google (scopes `openid`, `email`) |
| Access | Google accounts on the allowed list. Ask info@ablelabsinc.com to be added |

## What you can do

**Design and check a protocol**

- `create_protocol`, `add_step`, `save_protocol`, `load_protocol`, `list_protocols`
- `validate_protocol`, `simulate_protocol`
- Step types: `pick_up_tip`, `aspirate`, `dispense`, `mix`, `drop_tip`, `wait`, `move`

**Colour-matching loop**

- `show_color_palette`, `check_target_reachability`: choose a target colour and see whether the inks can reach it
- `suggest_recipes`: proposes dye recipes for the next round
- `check_round`: checks a round against the limits before it runs
- `execute_round`: runs the round. It needs approval from an operator (see below)
- `read_plate_colors`: returns the colour of each well and its distance to the target
- `show_run_report`, `show_color_swatches`: results of a loop

**Status and records**

- `device_health`, `get_robot_status`, `get_run_status`, `list_runs`, `tip_rack_status`
- `new_plate`, `new_tip_box`: declare a fresh plate or tip box
- `show_command_log`, `verify_run_records`

**Stop**

- `stop_run`, `pause_run`, `emergency_stop` are always available

## Operator approval

Tools that move the instrument do not run on the AI assistant's request alone. `check_round` returns a link to an approval page. An operator, signed in with a different account from the one that connected, approves the round there. The approval is valid for 5 minutes and for exactly the checked arguments. On the simulator the same rule applies, although nothing moves.

This server offers no other tool that moves an instrument.

## Try it

1. "Check the device status."
2. "Create a protocol named demo. Add these steps: pick up tips, aspirate 50 µL, dispense 50 µL, drop tips. Then validate and simulate it."
3. "I want to make teal. Check whether it is reachable, then suggest recipes for round 1 and check the round."

Step 3 ends with an approval link. To continue the loop, an operator approves the round on that page.

## Limits

- The simulator's colour readings are simulated. They show how the loop works and do not predict a real result.
- Passing on the simulator does not make a run safe on a real instrument. The real deck, tips and server checks happen only on the instrument.
- During the review period all users of the simulator share one workspace. Do not store confidential protocols in it.

## Changelog

| Date | Change |
|---|---|
| 2026-12-03 | Product tool list (27 tools) and instructions. Replies in English |
| 2026-11-09 | Status page for the colour loop, declarative new-plate and new-tip-box tools |
| 2026-11-05 | Tip-box state and start column, lamp control |
| 2026-10-30 | Hosted simulator opened |

## Support

info@ablelabsinc.com

## Privacy

See [PRIVACY.md](PRIVACY.md).
