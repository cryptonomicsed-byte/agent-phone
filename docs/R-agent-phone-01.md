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

## Packaging note (AP-2)

This section is a note about how a Rust version would reach its users. It creates no crate and changes no code.

### How agent-phone is installed today

- `pyproject.toml` uses `setuptools` as the build backend. It is pure Python, with `dependencies = []`.
- `agent-voice` installs it straight from a git commit. Its `requirements.txt` has `agent-phone @ git+https://github.com/cryptonomicsed-byte/agent-phone.git@39d91960ba70c0be2da9bab6c271530d896a9507`. `pip` clones that commit and builds it on the machine that runs the install.
- A pin is a full commit hash, so it never changes under the consumer. Nothing in this plan alters `39d91960`. The pin only moves when the `agent-voice` side bumps it (AV-2).

### What changes once a Rust crate exists

A git install of a package with a Rust extension has to compile that extension on the install machine. That needs a Rust toolchain (`cargo`, `rustc`) and a build backend that can drive it (the usual choice for PyO3 is `maturin`). Today's install needs neither. Any host that installs `agent-voice` (laptop, VPS, container image, phone) would pick up that new requirement unless it is handled.

### Options, with the trade-off for each

| Option | What it means | Cost |
| --- | --- | --- |
| A. Build from source on install | Switch the backend to `maturin`. The existing `git+https://...@<commit>` pin keeps working. | Every install host needs Rust. Slow installs. |
| B. Prebuilt wheels | CI builds a wheel per platform and attaches it to a GitHub release. `agent-voice` pins the wheel URL plus its hash. | A platform with no wheel falls back to option A or fails. Which platforms must be covered is not known yet. |
| C. Keep a Python fallback | The Python `identity.py` stays importable. Python uses the Rust module when it is present and the Python code when it is not. | Two implementations to keep identical. The parity tests above are the guard. |

### Not decided here

- Which option to use is not decided. It needs the owner and the `agent-voice` side, because they set the pins and know where the stack is installed. This PR does not pick one.
- Which platforms must have wheels is not known. It would have to be listed from where `agent-voice` is actually deployed. Nothing in this repo says.
- Whichever option is chosen, the rule from "Proposed seam" holds: Python keeps the current import names, and there is no second public API. A consumer's `from agent_phone import ...` lines do not change.

### Gate before any Rust packaging work

1. The five parity tests above exist and pass on Python.
2. The owner has chosen A, B or C.
3. The `agent-voice` agent has agreed how the pin changes, as a separate PR in that repo.

## Evidence

- Plan path: `docs/R-agent-phone-01.md`
- Test names: the eleven names in the two lists above
- Packaging note: the "Packaging note (AP-2)" section above
