# R-agent-phone-01: plan to move identity and sessions to Rust

This file is the plan. It does not move any code. Master `39d91960` is still Python.

The row asks for a Rust target for identity and sessions, starting with `identity.py`. The eco card calls that Rust layer Èṣù. Parity tests are named here so a later change can be checked before any code moves.

## What this plan does not decide

R-agent-phone-03 stays open. Two documents disagree, and this plan does not pick one:

- `agent_phone/identity.py` and the README (repositioned 2026-08-20, merged pull request #1) treat the npub as the root. A Sui name and a Sui address are optional fields on the binding.
- `WHAT_WE_ARE_BUILDING.md` still says SuiNS is the root of trust.

The later Rust port copies the current functions in `identity.py` and `nip46.py`. It does not edit either document. Bino records the choice on R-agent-phone-03.

## What moves later

| Piece | File today | When |
| --- | --- | --- |
| Identity | `agent_phone/identity.py` | First code change after this plan |
| Sessions | `agent_phone/nip46.py` | After the session tests below pass on today's Python |

Identity functions in that first change:

- `Identity.generate`
- `Identity.from_nsec`
- `nsec`, `npub`, `pubkey`
- `build_metadata_event`
- `build_binding_engram`

`Identity.birth` stays in Python. It already builds the IP-root event through `ip_root.py`, and `ip_root.py` is not part of this row. After the move, `birth` calls the Rust key generator and the existing Python IP-root builder.

Session functions in the second change:

- `build_unsigned`
- `PhoneSigner.connect`
- `PhoneSigner.sign_event`
- `PhoneSigner.agent_npub`
- `PhoneSigner.close`

The phone process still must not hold the long-term key. The bunker stays outside the crate. A stolen transport key still costs a session, not the identity.

## What stays Python

- `agent_phone/signaling.py`
- `agent_phone/presence.py`
- `agent_phone/voicemail.py`
- `agent_phone/reticulum.py`
- `agent_phone/cli.py`
- `agent_phone/ip_root.py`
- `live_roundtrip.py`

## Proposed seam

A crate at `rust/esu-identity`. This pull request does not create it.

Python keeps the current import names. The crate is reached through PyO3, so `tests/test_agent_phone.py` stays the check. There is no second public API.

## Parity tests that already exist

These are in `tests/test_agent_phone.py`. The same assertions must pass after the identity move:

- `test_identity_generate_roundtrip`
- `test_metadata_event`
- `test_binding_engram`
- `test_identity_birth_returns_ip_root`
- `test_identity_birth_sig_verifies`
- `test_identity_birth_with_owner_npub`

## Parity tests to add before any Rust code

These tests are not in the repo yet. They are the gate. Write them against today's Python, and do not start the Rust crate until they pass.

Golden vectors use a fixed test key written in the test file, not a live agent key. They lock the event id and the signature bytes:

- `test_metadata_event_golden`
- `test_binding_engram_golden`

Session tests, also not written yet:

- `test_build_unsigned_omits_id_and_sig`: `build_unsigned` returns `kind`, `pubkey`, `created_at`, `tags`, and `content`, and it has no `id` and no `sig`.
- `test_phone_signer_holds_transport_key_not_agent_key`: `PhoneSigner` stores a 32-byte transport key and does not accept or store an nsec.
- `test_phone_signer_sign_event_requires_connect`: `sign_event` raises `RuntimeError` until `connect()` has run.

## Order

1. This plan. No code moves.
2. Add the five tests named above. They must pass on master.
3. Add the Rust crate for the `identity.py` functions only. The six existing tests and the two golden tests pass.
4. Add the Rust crate for `nip46.py`. The three session tests pass.

Step 3 and step 4 copy current behavior. They must not change which field is the root. That choice stays on R-agent-phone-03.

## Evidence

- Plan path: `docs/R-agent-phone-01.md`
- Test names: the eleven names in the two lists above
