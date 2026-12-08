# Zero-Pressure Talk-Spurt Conveyor Gateway with Time-Bin Custody Tags for Radio Interoperability

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Crisis Management](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=crisis-management)

---

### Why We Invented This Technology
Firefighters, medics and police in the US depend on Project 25 (P25) digital radios, but vendor-proprietary and patent-protected add-ons (proprietary encryption, trunking extensions, vocoder licensing) layered on the open standard keep portables at roughly $1,500-$5,000+ each, against about $400-$1,200 for analog/DMR radios and sub-$500 TETRA handsets abroad. The people who suffer are roughly 675,000 volunteer firefighters (my estimate from memory) and the tens of millions of rural residents they protect: departments that cannot afford compliant radios lose direct contact with neighbouring agencies during wildfires, floods and mass-casualty events, which shows up as delayed mutual aid and responder injuries and deaths. If nothing changes, agencies keep paying a several-fold markup on equipment replaced every 7-10 years, a burden I estimate at billions of dollars per refresh cycle nationally, while the poorest departments stay cut off. The price figures come from a volunteer-department buying guide and from testimony dating to about 2010-2013; I found no authoritative current procurement price.

### The Innovation
## Abstract
This is a scene-deployable, open-hardware voice gateway that treats each push-to-talk transmission as a discrete item on a zero-pressure accumulation conveyor instead of a real-time audio patch. Items from different radio networks are buffered, globally sequenced, and released on each channel when it is clear, with backlog-governed time-scale compression. Borrowing time-bin encoding and the no-cloning principle from quantum communications, each relayed item carries a pulse-interval custody tag designed to survive low-rate vocoders, plus an envelope fingerprint. Independent gateways and unknown console patches therefore cannot loop or duplicate traffic, with no shared backhaul and no protocol decoding. One licensed P25 donor radio is time-shared by many low-cost handsets, giving volunteer departments scene-level access to regional networks.

## Background & Prior Work
Scene interoperability today relies on real-time audio gateways (JPS ACU series, C-AT ICRI), vehicular repeaters (Futurecom DVRS, Pyramid SVR) and open-source linking software (AllStarLink). All bridge audio live. Simultaneous talkers on different networks destroy each other, first syllables clip during trunked channel grants, and repeater tails or a second gateway cause "ping-pong" loops, so doctrine restricts incidents to one managed gateway.

Partial fixes exist:
- **JPS adaptive transmit delay (US 10,630,846):** buffers one port's audio until the talk-permit tone is detected.
- **US 5,555,447:** pairs time-compressed speech with a FIFO during channel set-up inside a radio.
- **US 5,157,728:** shortens silence gaps in a delay line.
- **US 2009/0258608:** time-shifts PTT media in IP networks.
- **US 8,126,494:** suppresses gateway loops by matching RTCP identifiers over a common IP network.

None of these found items orders accumulated traffic across ports or enforces single custody in-band across unrelated gateways and encrypted proprietary networks.

## Competitive Landscape & Strategic Edge
Incumbents (Motorola Solutions, L3Harris, JPS, Cubic, Codan) monetize interoperability inside the protocol: licensed trunking, AES and ISSI/CSSI options sold per radio or per link. Their gateways assume a managed IP backhaul and a trained operator. The blind spot is the belief that interoperation requires either protocol membership or live audio coupling. A protocol-blind node that sees only baseband audio and two binary lines per radio needs no vocoder, trunking or encryption license. Tolerating about one second of ordered delay removes the collision, clipping and loop failures that make patches fragile. Coordination data rides inside the audio envelope itself, so gateways from different agencies cooperate without prior arrangement.

## Core Concept
**Architecture.** A single-board computer (Raspberry Pi class) hosts one CM108-class USB audio interface per port. Each interface provides audio in/out, a PTT output and a carrier-operated-squelch (COS) input, cabled to the accessory connector of an unmodified, type-accepted donor radio. A typical set is one regional P25 trunked/AES radio plus one radio per low-cost analog, DMR or NXDN channel. The gateway never decodes an air protocol. Every licensed feature stays inside the single donor radio, which all low-cost handsets on scene time-share.

**Accumulation zones.** Each COS-bounded transmission is captured (8 kHz, 16-bit) as an item and given a global index n by ingress start time. Items under 250 ms are discarded, and leading silence is trimmed. Each port e owns a zone queue Q_e holding, in n order, all items from other ports permitted by a routing matrix. The head item is released only when all three conditions hold:
- **(a) Channel clear:** COS_e has been idle for g_e (default 300 ms, chosen shorter than typical human reply latency so queued items win the gap).
- **(b) Tag check done:** the ingress tag check (below) has completed; release then proceeds cut-through while capture continues.
- **(c) Lead-in elapsed:** after PTT assertion, a fixed 150–400 ms on conventional channels, or talk-permit-tone detection on trunked ports (the known technique of US 10,630,846, used here but not claimed).

A zone never keys over a detected carrier. Simultaneous talkers on different networks are therefore both retained and heard everywhere in the same order.

**Belt speed control.** Playback uses WSOLA time-scale modification at rate r_e = clamp(1 + k(B_e − B_0), 1, r_max). B_e is the seconds of audio queued for zone e, with B_0 = 1 s, k = 0.05 s⁻¹ and r_max = 1.3. When B_e exceeds 2 s, internal pauses longer than 250 ms are truncated to 250 ms. By work conservation, backlog stays bounded when ρ_e/r_max + λ_e·o_e < 1 − u_e, where:
- ρ_e is the fraction of time other ports generate speech for e;
- λ_e is the item rate;
- o_e is the per-item overhead (lead-in, tag and gap, about 0.8 s);
- u_e is the local occupancy of channel e.

Illustrative case: four channels, each 20% occupied with 6 s items, give 0.6/1.3 + 0.1 × 0.8 = 0.54 < 0.8.

**Time-bin custody tag.** After the lead-in, the gateway emits three 60 ms bursts of a voiced-like harmonic complex (f0 = 160 Hz, harmonics to 2.4 kHz), then 80 ms of silence. The onset-to-onset intervals Δ1, Δ2 ∈ {120, 180, 240, 300} ms carry four bits: a 2-bit time-to-live (TTL), a 1-bit belt state (more items queued, or belt clear) and one parity bit. The commonest code uses the shortest intervals, giving a 380 ms tag; the longest is 740 ms. The decoder uses only the 300–2500 Hz energy envelope at 10 ms resolution with ±30 ms decision windows. Information lies in arrival-time bins, not in spectrum, just as time-bin qubits are used where the channel scrambles other degrees of freedom. The tag is designed to survive 20 ms-frame vocoders (IMBE, AMBE+2): a 60 ms burst fully fills at least two frames, and expected onset error is one frame.

Custody rules:
- Gateways emit TTL = 0 by default.
- An ingress item bearing a valid tag with TTL = 0 is never conveyed.
- An item with TTL > 0 is conveyed only on ports configured as chain links, with the tag stripped and regenerated at TTL − 1.
- Untagged speech is recognized by early template rejection (energy continuing beyond 90 ms), typically within about 150 ms of speech onset.

**No-cloning ledger and decoy probes.** Each item's fingerprint is its log-energy envelope in 20 ms frames, mean-removed and band-passed to 2–8 Hz modulation rates over the first 2 s. An ingress item is declared a clone if it correlates at 0.7 or above (initial threshold) with a ledger entry from the last 60 s. The search covers lags of ±1 s and rates of 1.0–1.3 in 0.05 steps. A clone is not conveyed, and any queued copy destined for the port where it was heard is cancelled as already delivered. Ambiguous matches (0.5–0.7) are delivered, since duplication is safer than loss. A random release backoff (0–3 × 100 ms) stops two gateways keying together.

At start-up or on operator demand, the gateway emits a 1 s tagged decoy item on each port and listens on the others for 3 s. A returning decoy reveals an external bridge (a dispatcher console patch or another gateway) and measures its latency and repeater tail, which automatically sets g_e and the lead-in.

**Human belt-state cue.** After the last queued item for a zone, a 100 ms, 440 Hz "belt-clear" tone is appended; consecutive items are separated by no tone. Users follow the familiar repeater courtesy-tone convention and reply after the beep. Items older than 20 s receive a double-beep prefix. A designated command port may receive head-of-line induction.

Added speech-onset delay when uncontended is about 0.7–1.3 s (design estimate: template rejection, lead-in and tag).

## Physics & Logical Feasibility
Nothing exceeds commodity capability. Six 8 kHz streams with WSOLA and envelope correlation are a trivial load for a quad-core ARM board. Storage is 16 kB/s per stream, about 58 MB per hour. Compression is capped at 1.3× plus pause trimming, a deliberately conservative ceiling whose intelligibility through vocoders still needs measurement. The stability inequality is plain work conservation.

The tag relies only on frame-level energy, which 20 ms-frame vocoders transmit. Pulse-position signalling through speech codecs has precedent in the eCall in-band modem (3GPP TS 26.267), although its survival through IMBE/AMBE+2 and radio noise suppression is an expectation requiring bench verification. The quantum-communications borrowing is architectural (heralded segment storage, time-bin coding, single custody, decoy probing). No quantum hardware or quantum security is involved or claimed.

Assumptions: donor radios expose audio, PTT and COS; trunked ports emit a detectable talk-permit tone.

## Implementation Readiness & Key Constraints
- **Months 1–3:** build three prototypes from existing parts (SBC, CM108 interfaces, accessory cables, battery). Estimated bill of materials is $250–400 per four-port unit excluding donor radios.
- **Months 3–6:** bench-test tag and fingerprint survival across analog FM, DMR, NXDN and P25 Phase 1/2, including tandem paths and AES-enabled donors.
- **Months 6–12:** exercises with volunteer departments and a regional communications-unit leader.

Estimated development cost is $6,000–8,000, mostly hardware and used test radios, with software built on existing open-source audio libraries.

Constraints:
- Donor radios operate under their existing FCC Part 90 licenses, and the gateway adds no RF emitter.
- Connecting to a regional trunked system needs the system owner's authorization, as any patch does.
- Accessory pinouts vary by radio model and need a cable library.
- Tone-detection thresholds must be tuned per radio family.

## Utility & Purpose
A volunteer or rural department keeps its affordable analog or DMR handsets and reaches the regional P25 talkgroup through one donor radio, often a cache radio the region already issues. It no longer has to equip every member with P25 trunking and encryption options priced at the levels the problem statement cites. Mutual-aid partners arriving with their own gateways or patches no longer risk loops, so setup does not depend on a specialist. Immediate uses include wildland-urban interface fires, multi-agency vehicle incidents, search and rescue, and planned events. In each, simultaneous transmissions that a real-time patch would lose are delivered in order.

## Potential Applications & Impact
Beyond fire and EMS, the conveyor serves:
- utility restoration crews, public works, school security and hospital incident command;
- humanitarian deployments mixing commercial, amateur and government radios;
- chain mode (TTL > 0), which strings gateways into linear relays for tunnels, canyons or high-rise stairwells.

The envelope-domain tag is a general, license-free signalling layer across any voice path. It could carry other small state such as channel congestion or evacuation cues, and offers researchers a tool for measuring opaque proprietary networks from the outside. The item ledger also yields a time-ordered incident audio record for after-action review.

Longer term, showing that ordered near-real-time delivery is operationally acceptable would weaken the premise that interoperability must be bought per handset. That could shift procurement toward open scene-level equipment and inform future standards work.

## Market/Adoption Feasibility (If Applicable)
Per-unit cost is roughly one-tenth of a single high-tier P25 portable (estimate), and assembly needs only soldering of accessory cables. Distribution can follow the amateur-radio and AllStarLink kit model, with small integrators offering assembled, ruggedized versions.

Barriers are institutional:
- regional system owners must authorize donor-radio patching;
- communications-unit leaders must accept delayed delivery in doctrine;
- training must teach "reply after the beep."

Enablers are existing: inexpensive single-board computers, CM108 interfaces, open time-scale-modification libraries, and widespread cache-radio programs. Open publication prevents feature licensing from reappearing at the gateway layer.

## Risk & Counterarguments
- **Latency:** an added second, and more under contention, is unwelcome for MAYDAY traffic. Priority induction mitigates but does not remove this, and immediately-dangerous-to-life tactical channels should stay direct.
- **Signal survival:** vocoder noise suppression may distort tags, and envelope fingerprints may yield false matches. The fail-safe is delivering duplicates.
- **Security and features:** plaintext audio exists inside the gateway, breaking end-to-end encryption exactly as existing patches do. Unit ID and emergency-button signalling are not conveyed.
- **Scope:** this is scene-level interoperability, not network membership, and range is bounded by the low-cost radios.
- **Policy:** system owners may prohibit patches, and tag bursts add brief audible noise to each relayed transmission.

## Open Questions & Future Research Directions
- Measured tag error rates and fingerprint receiver-operating curves across IMBE, AMBE+2 and tandem transcoding.
- Intelligibility of 1.1–1.3× compressed speech through vocoders under fireground noise.
- Optimal g_e against human turn-taking.
- Whether belt-state cues actually prevent conversational crossing.
- Whether keyword spotting can safely trigger priority induction.
- Formal analysis of multi-gateway backoff convergence.
- Extended tags with forward error correction for larger payloads.
- Wideband receive-only RF power sensing as an independent delivery herald.
- Human-factors work with communications-unit leaders to set limits on acceptable item age.
- A conformance test suite, so independently built gateways interoperate without a certifying body.

## Novelty Threshold Justification
**Medium Novelty.** The individual buffering techniques are published:
- talk-permit-triggered release ([US 10,630,846](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10630846));
- compression with a FIFO ([US 5,555,447](https://patents.google.com/patent/US5555447));
- PTT time-shifting ([US 2009/0258608](https://patents.google.com/patent/US20090258608A1/en));
- out-of-band loop suppression ([US 8,126,494](https://patents.google.com/patent/US8126494)).

These are used here but not claimed. What was not found in three searches or recalled is:
1. cross-port, globally ordered zero-pressure accumulation of half-duplex transmissions among heterogeneous radio ports;
2. an envelope-domain pulse-interval custody tag carrying TTL and belt state through vocoders, encryption and third-party patches;
3. an envelope-fingerprint ledger with decoy probes that enforces single custody among uncoordinated gateways without backhaul or protocol decoding.

The search was limited, so absence of prior art is not established.

## References & Prior Art Checks
Found by search (URLs below): US 10,630,846; US 5,555,447; US 5,157,728; US 2009/0258608 A1; US 8,126,494; US 4,821,310; IETF draft-ietf-avt-tones.

From recall:
- 3GPP TS 26.267 (eCall in-band modem).
- Verhelst & Roelands, WSOLA, ICASSP 1993.
- Briegel et al., quantum repeaters, PRL 1998.
- Brendel et al., time-bin entanglement, PRL 1999.
- Lo, Ma & Chen, decoy-state QKD, PRL 2005.
- Wootters & Zurek, no-cloning, Nature 1982.
- AllStarLink project.
- JPS ACU and C-AT ICRI product lines.

**Prior art searched:**
1. Query: "radio interoperability gateway store-and-forward buffer simultaneous push-to-talk transmissions queued sequential playback time-compressed speech patent land mobile radio patch". Used:
   - [US20090258608A1](https://patents.google.com/patent/US20090258608A1/en)
   - [US 5,157,728](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5157728)
   - [US20160036624A1](https://patents.google.com/patent/US20160036624A1/en) (reviewed, call-setup queueing only)
2. Query: "audio gateway patch loop prevention "ping-pong" multiple gateways in-band tone tag through IMBE AMBE vocoder pulse position data P25 interoperability". Used:
   - [US 8,126,494](https://patents.google.com/patent/US8126494)
   - [draft-ietf-avt-tones](https://datatracker.ietf.org/doc/draft-ietf-avt-tones/06/)
3. Query: "patent push-to-talk audio buffering during trunked channel grant delay time compression catch up to live playback talk-permit tone two-way radio". Used:
   - [US 10,630,846](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10630846)
   - [JPS Adaptive TX Delay](https://jps.com/adaptive-transmit-delay/)
   - [US 5,555,447](https://patents.google.com/patent/US5555447)
   - [US 4,821,310](https://patents.google.com/patent/US4821310A/en)
   - [US 7,580,706](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7580706) (reviewed)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/zero-pressure-talk-spurt-conveyor-gateway-with-time-bin-custody-tags-for-radio-interoperability)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-zero-pressure-talk-spurt-conveyor-gateway-with-time-bin-custody-tags-for-radio-interoperability)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-zero-pressure-talk-spurt-conveyor-gateway-with-time-bin-custody-tags-for-radio-interoperability)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Zero-Pressure-Talk-Spurt-Conveyor-Gateway-with-Time-Bin-Custody-Tags-for-Radio-Interoperability.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Zero-Pressure-Talk-Spurt-Conveyor-Gateway-with-Time-Bin-Custody-Tags-f.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Zero-Pressure-Talk-Spurt-Conveyor-Gateway-with-Time-Bin-Custody-Tags.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/lQ2E8Bt7N5H3d9iRKU7BAcCyJE-vqSrkXMhqyhoBeKY)
- [View Implementation Guide on Arweave](https://arweave.net/w5ZfVPpUz8Fomr_R11R_galZWvEcRmXikKVfwOaB5a4)

**Suggested Citation:**
> Unpatentable.org (2026). *Zero-Pressure Talk-Spurt Conveyor Gateway with Time-Bin Custody Tags for Radio Interoperability.* Defensive Publication Series.
> https://unpatentable.org/innovation/zero-pressure-talk-spurt-conveyor-gateway-with-time-bin-custody-tags-for-radio-interoperability

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Crisis Management",
  "published": "2026-12-08",
  "arweave_main_tx": "lQ2E8Bt7N5H3d9iRKU7BAcCyJE-vqSrkXMhqyhoBeKY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "w5ZfVPpUz8Fomr_R11R_galZWvEcRmXikKVfwOaB5a4",
  "value_unlocked": "$9.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
