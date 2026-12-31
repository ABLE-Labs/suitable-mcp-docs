# Privacy Policy: ABLE Labs MCP Services

[Home](/) · [SUITABLE](/SUITABLE) · [NOTABLE](/NOTABLE) · [Privacy](/PRIVACY)

Effective date: 31 December 2026

**Interim version.** This is an interim policy. It describes what the three hosted simulator servers do today. It has not yet been reviewed by legal counsel, and we may change it after that review. We will post every change on this page.

ABLE Labs, Inc. ("ABLE Labs", "we") provides MCP services that let an AI assistant design, check and simulate liquid-handling protocols for ABLE Labs instruments. This policy explains what data these services collect, why, and how long we keep it.

## 1. Services covered

This policy covers three hosted simulator servers that ABLE Labs runs:

- **SUITABLE simulator.** It designs and simulates protocols for the SUITABLE liquid handler. It also runs a colour-matching loop on a virtual plate.
- **NOTABLE simulator.** It designs and simulates protocols for the NOTABLE liquid handler. It can save protocols as files.
- **NOTABLE-96 simulator.** It designs and simulates protocols for the NOTABLE-96 liquid handler. It can save protocols as files.

These servers run simulations. The SUITABLE and NOTABLE simulators are not connected to any instrument. The NOTABLE-96 simulator can also offer a **device link**, which connects your account to a NOTABLE-96 instrument. It is used only if you ask for it: you enter the 6-digit code shown on the computer next to the instrument, and a person at that computer allows the connection. If you do not use the device link, no instrument is involved.

All three servers are open to any Google account with a verified e-mail address.

Other servers that are connected to an instrument are not covered by this policy.

## 2. Data we collect

**Sign-in.** You sign in with Google. For each sign-in, Google tells our server your e-mail address, your Google account identifier, and whether the e-mail address is verified. We only accept accounts whose e-mail address is verified. We do not store your sign-in token. We send it to Google to check it, and keep only a one-way fingerprint of it, together with your e-mail address and account identifier, in server memory for a short time. On the hosted simulators you can also connect by entering only the server address. In that case our server runs the Google sign-in for you and keeps a sign-in record, described in the tables below.

**SUITABLE simulator**

| Data | Source | Purpose | Where it is kept |
|---|---|---|---|
| E-mail address | Google, when you sign in | To record who made each call | Command log (on the server disk) and system log |
| Command log: for each tool call, the time, the tool name, a shortened summary of what you asked for (long text and long lists are cut), and a short summary of the reply | Created by the server | Traceability and troubleshooting | On the server disk |
| Colour-loop results: the readings and results of each round, and the report and swatch pages that show them | Created by the server | To show you your results. The readings, without account or loop names, are also used for the colour palette and the reachability guide of every account | On the server disk. The name of your loop carries a short code made from your Google account identifier, not your e-mail address |
| Protocols you create | Your requests through the AI assistant | To check, simulate and export them | The protocol itself is kept in server memory only and is lost when the server restarts. A shortened copy of each `create_protocol` and `add_step` request (steps, wells, volumes, names; long text and long lists are cut) is also written to the command log on the server disk |
| Sign-in record (only when you connect by server address): your e-mail address, your Google account identifier, the identifier of the connecting application, an expiry time, and a one-way fingerprint of the renewal token | Google, when you sign in, and created by the server | To keep you signed in without asking Google again at every call | On the server disk. We do not store the renewal token itself, access tokens or Google tokens |
| Registration of the connecting application (only when you connect by server address): its identifier, name and return address, the times it was registered and used, and the Google account identifier of the first account that signed in through it | The AI service you connect from, and created by the server | To let the application connect without a manual setup | On the server disk |

The plate and the tip box on the SUITABLE simulator are shared by every account. Plate colours are values of a virtual mixing model, not measurements of real dyes.

**NOTABLE and NOTABLE-96 simulators**

The two servers are separate. Each keeps its own data as described below.

| Data | Source | Purpose | Where it is kept |
|---|---|---|---|
| Open protocols (drafts) | Your requests through the AI assistant | To check and simulate them | In server memory only. A draft closes after 24 hours without use, and all drafts are lost when the server restarts |
| Protocols you save as files | Your request to save | To let you open them again later | On the server disk, in a folder named by a code made from your Google account identifier. Each file also records your e-mail address as its creator. The limit is 20 files per account |
| Sign-in record (only when you connect by server address): your e-mail address, your Google account identifier, the identifier of the connecting application, an expiry time, and a one-way fingerprint of the renewal token | Google, when you sign in, and created by the server | To keep you signed in without asking Google again at every call | On the server disk. We do not store the renewal token itself, access tokens or Google tokens |
| Registration of the connecting application (only when you connect by server address): its identifier, name and return address, the times it was registered and used, and the Google account identifier of the first account that signed in through it | The AI service you connect from, and created by the server | To let the application connect without a manual setup | On the server disk |

The NOTABLE and NOTABLE-96 simulators do not keep a command log. Their system logs do not contain e-mail addresses. They can contain the name of a protocol file you save or delete, and error messages.

**Device link (NOTABLE-96 simulator, only if you connect an instrument)**

| Data | Source | Purpose | Where it is kept |
|---|---|---|---|
| The link between your account and the instrument: your Google account identifier, the instrument's name, and an identifier of the computer next to it | Created by the server when you enter the code | To send your requests to that instrument and to no other | In server memory only. The link ends when you or the person at the instrument disconnect, when the instrument's computer has been offline for 5 minutes, after 8 hours without a request to the instrument, or when the server restarts |
| Requests to the instrument: the tool name, its input, your e-mail address and Google account identifier, and the protocol when you prepare a run | You, through the AI assistant | To show the person at the instrument who is asking, and to carry out the request | Passed on to the instrument's computer and not stored on the server disk. That computer shows your e-mail address on its screen, and its program window shows one line per request with your account identifier, the tool name and the first words of the reply. A protocol you prepare is saved in the instrument's app |
| Connection records: when an instrument's computer registers, connects to an account or disconnects | Created by the server | Troubleshooting and security | In the system log on the server disk. They hold a shortened identifier of the instrument's computer and a one-way fingerprint of your account identifier, not your e-mail address |

**All servers**

| Data | Source | Purpose | Where it is kept |
|---|---|---|---|
| Access logs (time, IP address, request path, response status, client software) | Created by the web server | Troubleshooting and security | On the server disk. The Google Cloud load balancer in front of the servers also writes a request log for every request (time, IP address, host and path, client software, referrer, response status and size) to Google Cloud Logging. It does not contain the request body or your sign-in token |
| System log (service messages such as refused sign-ins, rate-limit refusals and session limits; on the SUITABLE simulator also one line per tool call with the tool name, your e-mail address and the outcome) | Created by the servers | Troubleshooting and security | On the server disk |

Text that you or your AI assistant put into a tool call, such as a protocol name or a note, can appear in the records above. Please do not put personal data or confidential information into protocols.

We do not receive or store your conversation with the AI assistant. The conversation stays with the AI service you use. Our servers receive only the tool calls that the assistant sends. The replies of our servers go back to that AI service, which handles them under its own policy.

## 3. How we use data

We use the data only to provide and secure the service: signing you in, running your requests, showing your results, keeping records of calls, and fixing faults. We do not sell personal data and we do not use it for advertising.

## 4. Where data is stored and who processes it

All servers run on Google Cloud virtual machines in the Seoul region (South Korea). The load balancer in front of them is a global Google Cloud service: your connection ends at a Google location near you, and its request log is stored in Google Cloud Logging without a fixed region. Google Cloud processes data on our behalf as our hosting provider. Google provides sign-in. If you use the device link, your requests and your e-mail address also go to the computer next to the instrument you connect. That computer is run by whoever operates the instrument: ABLE Labs, or the organisation that has it. We do not share personal data with other third parties, except where the law requires it.

## 5. How long we keep data

| Data | Retention |
|---|---|
| SUITABLE protocols | The protocol: removed when the server restarts. The shortened copy in the command log: no fixed period yet, kept until we delete it |
| NOTABLE and NOTABLE-96 open protocols (drafts) | Kept in memory only. Closed after 24 hours without use, and removed when the server restarts |
| NOTABLE and NOTABLE-96 protocols you save as files | Until you delete them. You can ask your AI assistant to delete a saved file at any time |
| Device link between your account and an instrument (NOTABLE-96) | Kept in memory only. Removed when the link ends, as described in section 2 |
| Protocols saved in the instrument's app through the device link | Until the operator of the instrument deletes them |
| Command log and colour-loop results (SUITABLE) | No fixed period yet. Kept until we delete them |
| Access logs and system logs on the server disk (all servers) | No fixed period yet. Kept until we delete them |
| Load balancer request log (Google Cloud Logging) | 30 days |
| Sign-in record (hosted simulators) | Stops working 30 days after its last renewal. Each use of the connection renews it. An expired record is deleted from the disk within 6 hours after it expires |
| Registration of the connecting application (hosted simulators) | No fixed period yet. Kept until we delete it, or until the server removes the oldest registrations to stay under its limit |

We have not yet set fixed retention periods for the command log, the colour-loop results and the logs on the server disk, and the servers do not delete them automatically. We are working on this and will update this page when the periods are set.

## 6. Your choices

You can delete a protocol you saved on the NOTABLE or NOTABLE-96 simulator at any time by asking the AI assistant to delete it. You can also ask us to show or delete your data by writing to info@ablelabsinc.com. We will reply within 30 days and tell you what we can do. The SUITABLE command log is an append-only record, so today we cannot remove single entries from it.

To end a sign-in on a hosted simulator, remove the connector in your AI service; the record then expires and is deleted as described in section 5. You can also ask us to delete it.

To end a device link, ask the AI assistant to disconnect the instrument, or ask the person at the instrument to press Disconnect.

## 7. Security

Access requires Google sign-in over an encrypted connection. Access to the servers is restricted to authorised ABLE Labs staff. Other accounts cannot open your protocols and cannot see your loop names. The simulated plate, the tip box and the colour readings (without names) are shared by all accounts on the SUITABLE simulator.

With the device link, an instrument is connected to one account at a time, and only after a person at its computer allows it. Each run starts only after that person approves it on that computer. The connected account can pause or stop a run without a further approval.

## 8. Changes to this policy

We post changes on this page and update the effective date.

## 9. Contact

ABLE Labs, Inc.
info@ablelabsinc.com
