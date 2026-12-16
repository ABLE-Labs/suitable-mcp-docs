# NOTABLE MCP Documentation

[Home](/) · [SUITABLE](/SUITABLE) · [NOTABLE](/NOTABLE) · [Privacy](/PRIVACY)

NOTABLE is the MCP server for the ABLE Labs NOTABLE 8-channel liquid handler. With it, an AI assistant writes a liquid-handling protocol from a plain-language request: it picks labware, pipettes and modules from the instrument's catalogue, builds the protocol step by step, verifies it against the deck layout and the instrument's rules, simulates it, and exports it as a file in the NOTABLE app's import format.

This page describes the hosted simulator. No instrument is connected to it, and nothing is ever run on a device. Running the instrument is not part of this server. Every tool reply starts with `SIMULATOR (hosted simulator: no device behind this server)`.

## Connect

| Item | Value |
|---|---|
| Server URL | `https://notable-mcp-sim.ablelabsinc.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.0 with Google (scopes `openid`, `email`) |
| Access | Any Google account with a verified e-mail address. No sign-up or request is needed |
| Tested with | claude.ai. A client that sends an Origin header other than `https://claude.ai` is refused. A client that sends no Origin header is accepted. Other clients are not tested yet |

## What you can do

16 tools.

**Look up what the instrument supports**

- `list_labware`, `get_labware`, `list_pipettes`, `list_modules`, `list_liquid_classes`

**Write a protocol**

- `create_protocol`: starts a protocol with its deck layout and pipettes
- `add_step`: adds one step at a time, in run order
- `discard_protocol`: closes one of your open protocols

**Check, simulate and export**

- `validate_protocol`: checks the shape of the protocol
- `verify_protocol`: judges the protocol against 9 criteria (deck, tips, volumes and more). Its label is the only verification text; no label means not verified
- `simulate_protocol`: reports the run step by step
- `export_app_protocol`: returns a file in the NOTABLE app's import format, in the reply. It refuses unless `verify_protocol` gives the protocol a label

**Keep your protocols**

- `save_protocol`, `list_protocols`, `load_protocol`
- `delete_protocol_file`: deletes one of your saved files, by name

Step types for `add_step`: `pick_up_tip`, `aspirate`, `dispense`, `mix`, `drop_tip`, `wait`, `manual_action`, and the module steps `coldplate_set`, `coldplate_off`, `magnet`, `shake_plate`, `run_thermocycler`, `control_odtc_door`. `move` is accepted but leaves the protocol without a label.

## Try it

1. "List the labware, pipettes and modules this instrument supports."
2. "Write a protocol that transfers 50 µL from column 1 of a reservoir to columns 1 to 3 of a 96-well plate with an 8-channel pipette, using fresh tips for each column. Verify it."
3. "Simulate the protocol."
4. "Export it for the NOTABLE app."
5. "Save the protocol, list my protocols, then delete it."

## Limits

**What the simulator is**

- Passing on the simulator does not make a run safe on a real instrument. The instrument runs a protocol only from the NOTABLE app, where its own checks apply. This server does not start, stop or control a run.
- The exported file names labware by reference keys. A label that ends with "requires labware library update" means the app's labware library must hold those keys before the file imports.
- Work done off the instrument (centrifuge, seal, read, incubate, moving a plate by hand) is written as a manual step.
- The server checks the exported file only against its own rules. It does not check that a particular version of the NOTABLE app will import it.
- Some things cannot be exported in this version: tip return (a dropped tip must go to the waste), adapters, plate lids, and an app file of more than 100 steps.

**Kept**

- A protocol you save is a file in a store of your own account. It stays until you delete it with `delete_protocol_file`. The server does not remove saved files by itself. Other accounts cannot see or read it.
- Saving under a name that already exists is refused: delete the old file first. Deleting a file cannot be undone.
- The saved file records your e-mail address as its creator. `list_protocols` shows it to you.
- Keep your own copy of anything you need.

**Not kept**

- An open protocol (draft) lives in the server's memory only. It is closed after 24 hours without use, and it is lost when the server restarts. Save it to keep it.
- An export is not stored. The file comes back in the reply: save it as a `.json` file yourself.
- Do not put confidential information in a protocol.

**Per account**

- 2 sessions at a time and 60 requests per minute (a burst of 20). A session ends after 10 minutes without a request, when your Google sign-in expires, or after 8 hours at most. When you open a third session, your oldest session that is not busy is closed; if both are busy, the new one is refused with a 503 answer.
- 2 tool calls in progress and 2 waiting at a time. Call the tools one at a time; a further call is refused at once and can be repeated. A tool call that runs longer than 60 seconds is stopped.
- 5 open protocols and 20 saved files. A protocol has at most 500 steps, and a saved file is at most 256 KiB. One step takes at most 2 KiB of arguments, 16 keys and 3 levels of nesting. A protocol (metadata and all steps) is limited to 12,000 JSON nodes: each object, list, key and value counts as 1. The `metadata` you send to `create_protocol` must fit in one 64 KiB request: write the wells of a slot that hold the same liquid and volume as one `liquids` entry with a `wells` list.
- A saving is refused when the store is nearly full.

**Whole server**

- 16 sessions in total. When they are in use, a new connection gets a 503 answer.
- 200 open protocols in total, from all accounts.
- A reply larger than 1 MiB is refused; the reply says its size.
- One request is at most 64 KiB. A larger one is refused before any tool runs, and the refusal may show as a connection error.
- Before sign-in, the server limits how many new sign-ins it checks with Google: 120 per minute in all, and 30 per minute from one IP address. Over the limit the answer is 503 or 429, and the request can be repeated a little later.

## Changelog

| Date | Change |
|---|---|
| 2026-12-14 | Hosted simulator open to any Google account. 16 tools. Saved files stay until you delete them. Per-account and whole-server limits |

## Support

info@ablelabsinc.com

## Privacy

See [PRIVACY.md](PRIVACY.md).
