# The pod process model

**Status:** first written 2026-11-22, against the babo office tree at `ed362d054`, then **re-based 2026-11-22 onto
`624151864`, the head it was placed on**, and every citation below is a line in
that head: `babo/office/relay.py` (375 lines),
`babo/office/hop.py` (174 lines), `relay/entrypoint.sh` (422 lines),
`relay/Containerfile`, and `docs/OFFICE-RELAY.md` (183 lines). Cove's head is
the merge of `dova/cove-wiring` into main (`c2e71b7`).

**What this is:** four decisions that are already made in code, written down so
that the next change can be judged against them instead of against taste.

**What this is not:** a design document. Nothing here is proposed. Where the code
is a promise rather than a mechanism, §5 says so.

---

## 0. The shape, in one paragraph

A pod runs one process that matters. That process is the relay, it is the pod's
only window, and it **is** the pod: when it exits, the container exits. Everything
that wants to act on a pod asks the relay, and the relay asks the agent over a
loopback door. The relay reports and does not decide. The Manager does not reach
into a pod and the UI does not reach past the Manager. Every layer's claim is
scoped to what that layer can observe, and a missing observation is `unknown` —
never `false`, never a default, never a terminal state invented by a client.

---

## 1. The relay is the pod

`relay/Containerfile:72` — `ENTRYPOINT ["tini", "--", "/app/entrypoint.sh"]`.
`relay/entrypoint.sh:422` — `exec gosu agent ruby /app/relay.rb`.

The `exec` replaces the entrypoint shell with the relay, so the relay is tini's
only child and tini exits when it exits. **There is no process inside a pod to
restart.** Every restart is a whole-pod restart, and the pod gets no second
chance to say where its work stood.

Three consequences, none of them optional:

1. Anything that must survive a restart must be **persisted before the relay
   dies**. That is why the order in §2 is an order and not a preference.
2. A supervisor inside the pod is not a small addition; it changes what the
   container is. This document does not propose one.
3. A "restart" cannot be verified from inside the process that asked for it — see
   H-6 in §4.

## 2. Stop is asked, never signalled

The relay's surface is five calls (`relay.py:11-47`, contract of record:
`docs/OFFICE-RELAY.md`; the five are specified there and are **not** restated
here). Two of them are the stop path:

- **`quiesce`** (`relay.py:270-283`) stops admitting work and returns the turn
  position. It is quiesce, not kill.
- **`flush`** (`relay.py:285-295`) persists and confirms. `persisted: true` is
  returned only when the agent's own answer says the store was written
  (`_store_written`, `relay.py:222-225`).

The position is **plural** (`relay.py:82-85`): the agent holds one lock per
session, so a pod can be running several turns at once, and a singular position
lets a Manager restart into a live one. `turns` carries `session`, `turn_id` and
`wall_started_at` and nothing else — the surface is closed (`relay.py:159-174`).

A half position is not an answer. `_says_turn_position` (`relay.py:181-213`)
enumerates five ways to be half of one — no boolean `in_flight`, no `turns` list, a
list that contradicts `in_flight` in either direction, a `count` that disagrees
with the list, a turn that cannot name its session or itself — and every one of
them is `unknown`. Forwarding any of them hands the caller a position they can
neither use nor check.

## 3. A claim belongs to the layer that can observe it

This is the whole of both files, and it is the same rule written four ways. State
them separately, because they fail separately.

1. **`unknown` is a claim; `false` is a different one.** Success fields are absent
   from an unknown payload, never defaulted (`relay.py:13-16`). `seen: false` is a
   claim a blind relay cannot make; `delivered: false` is a claim about an effect
   nobody observed.
2. **A timeout is `unknown`** (`relay.py:129-142`, `relay.py:325-329`). The relay
   cannot tell "never arrived" from "still working", so it says neither. `message`
   is the sharp case: **the door it uses today takes a whole turn and answers
   afterwards** (`relay.py:299-310`), so a 2xx means *the agent took a turn and
   returned*, not *an entry was queued* — and `delivered` is the strongest word
   that door can support and the weakest word a notification needs. The timeout
   sentence is worded for that door: "so whether it took the turn is unknown"
   (`relay.py:328`). When `/v1/office/message` lands, the call changes one
   constant and the word gets its ordinary meaning.
3. **A refusal is an answer; `unknown` is not.** A 4xx carrying `detail` is the
   agent's own words and passes through untouched. `404`/`405` are **not**
   refusals — they are the absence of a door, and the relay says so rather than
   reporting a router artefact as the agent's opinion (`relay.py:367-375`).
4. **The status code is a claim about this hop**, not about the agent. The handlers
   choose no status at all; the HTTP glue answers `200` even for an agent that
   never replied, because the relay is fine and the agent is not answering
   (`relay.py:17-20`). The absence of the success fields is the fact.

And the same rule in the other file, in a different shape: `HopResult(ok=False,
said=…)` makes **a failure a value, not an exception** (`hop.py:8-17`,
`hop.py:31-42`), so a page can render `unavailable`/`unknown` without a
`try/except` deciding what "empty" meant. The Manager's words are the verdict; the
client never invents a terminal state.

**The rule at a third layer, for the reader who thinks it is about HTTP:** a
resolver that answers a name it does not have returns NXDOMAIN, never silence.
Silence is what a dead resolver looks like. A pod that cannot tell "no such name"
from "the resolver is dead" has been handed the same lie one layer down.

> A denial is an answer. An absent answer is not a denial.

## 4. The operator is derived, never supplied — and the restart that kills its caller

`hop.py:160-174` — `operator_from_session(name, source)`: the operator comes from
the authenticated host-WG session, and **both halves travel**, because a name
without provenance is a string that satisfied a check, not an identity. A session
from any other door raises; an anonymous one is not admitted at all.

`hop.py:115-137` — `restart_ui` refuses an actor of any other class **before the
wire**, so the Manager's own class refusal is the second wall and not the first.
No new role exists: the operator is a host operator, named by the identity its WG
session already proved.

**H-6, and this is the decision most likely to be got wrong later.** The
replacement kills the process that made the call, so the write half can never see
a verdict (`hop.py:125-128`). It answers 202 and is best-effort. The only way the
pod that came up inside the restart learns what happened is the read half,
`restart_latest` (`hop.py:139-157`) — and the page does not say *which* restart,
so there is no handle and no verb on the wire to widen later. `boot_id` is absent
on purpose: it is the Manager's boot, not the pod's, so a pod correlating on it
would look like it worked and mean something else.

A `succeeded` here would be a lie told by a dead process. That sentence is the
reason this document has a §4 at all.

## 5. What is mechanism and what is promise

`relay.py:39-47` says it plainly: **only `message` has a route to knock on today**
— and at this head that route is `/v1/chat/completions` (`relay.py:74`), the
completion door, not the notification door. `status`, `quiesce` and `flush`
declare their paths (`relay.py:74-77`) and the agent grows the routes behind them,
importing the constants rather than re-typing them. Until they land, those three answer `unknown`, and **a row that expects
`unknown` from them is a pass, not a red.**

So of the four decisions above: §1 is structural, §3 and §4 are running code on
both sides, and §2 is a declared shape whose answers are honest but whose doors
are not built. A reader who cannot tell which part of this document is load-bearing
will build on the wrong one.

## 6. The one executable proof, and who runs it

Decision §1 is the only claim here that can be proved by an action rather than a
reading, and it is bomu's:

```bash
# On z620, with a relay pod running (name it):
POD=<relay-pod-name>

sudo podman ps --format '{{.Names}}\t{{.Status}}' | grep "^$POD"     # UP
sudo podman exec  "$POD" sh -c 'ps -o pid,ppid,comm -p 1; pgrep -af relay.rb'
sudo podman exec  "$POD" sh -c 'pkill -f relay.rb'                  # kill the relay
sleep 3
sudo podman ps -a --format '{{.Names}}\t{{.Status}}' | grep "^$POD"  # EXITED
sudo podman inspect -f '{{.State.ExitCode}}' "$POD"                  # the code
```

Expected: the container is gone from `ps`, appears in `ps -a` as `Exited (n)`, and
the exit code is whatever the relay's death produced under tini. If the container
survives the relay's death, §1 is false and this document is wrong at its base.

**Limit, checked 2026-11-22:** there is no relay pod on z620 to run this against.
The only agent-shaped container there is `neoclaw-test-agent`, whose entrypoint is
`/pod/start.sh` with `python3` as PID 1 — a different image from `relay/`. So §1
is read from `Containerfile:72` and `entrypoint.sh:422`, not observed, and this
document says so rather than borrowing a proof it does not have.

## 7. Two stacks, not one model

There are two pod designs in this tree and they answer the same question
differently. A claim from one is not evidence for the other.

| | `babo/office` (relay image) | Cove |
|---|---|---|
| network | 10.0.0.0/8, Router at 10.0.0.1 | 10.99.0.0/16, Router at 10.99.0.1 |
| route into the tunnel | `ip route add default via 10.0.0.1 dev wg0` (`entrypoint.sh:75-76`) | `ip route add default dev wg0` after the netns move (`cove/lib/cove/network.rb:128`) |
| peer allowed-ips | from `spawn.json`, per peer (`entrypoint.sh:52`) | one value, `wg_net`, for every peer (`network.rb:121`, `plan.rb:74`) |
| who configures it | the entrypoint, at boot, from a mounted spawn file | the Manager, in-place, through the Router's intent file |

The second row's last cell is why Cove has a router intent file and babo does not:
one is configured once at boot by the thing that starts it, the other is
reconfigured in place by a process outside the pod.

## 8. What this document does not decide

- **No supervisor.** See §1.
- **No second door.** The relay is the pod's only window; nothing else in the
  cluster talks to the agent (`relay.py:232-234` — the door is loopback in every
  real deployment, because the agent binds loopback and never the wire).
- **No egress.** Whether a pod may reach the internet is a separate ruling and a
  separate vocabulary; nothing here depends on the answer.
- **No opinion about the Valley, the baton, or anything outside the pod.**

A process model that grows opinions about its neighbours is a design document
wearing a description's clothes.

## 9. How to check this document

Every claim above cites a file and a line. If any citation no longer matches, the
document is stale and the code is right — fix the document, do not argue with the
code from here.

The three questions worth asking of any future change to this area:

1. Does it let something act on a pod without asking the relay? (§1, §2)
2. Does it turn a missing observation into a value? (§3)
3. Does it let a layer claim an outcome it could not have observed? (§3, §4, H-6)

If the answer to any is yes, the change is not wrong because of this document. It
is wrong because of what this document describes.
