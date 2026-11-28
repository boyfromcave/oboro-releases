# Protocol specification 0.5.1 and the bundling node's job protocol

What changed for miners with protocol specification 0.5.1, and the shape of the job protocol that
oboro 0.5.1 speaks. Adapted from the Ycash developers' update for miner provers of 2026-11-23.

## 1. What changed and why

- **A payout per proof (specification 0.5.1).** Every proof of a published node now has its own
  payout record, in slots A, I1, I2 and T:
  - System A's 4-to-1 job;
  - each System B Internal proof;
  - the System B Top proof.

  A table of distinct payout scripts sits in the tree field, and a record is a 2-byte index into it.
  Pay is per proof, by measured work weights (WORK_A, WORK_BI, WORK_BT; provisional).
- **The node's attribute cell** is H_node-recs(c_A || c_I1 || c_I2 || c_T), framed-hash identifier
  0x8a. The old host_rec and merge_rec cells are retired.
- **Coupling.** A node's System A proof and its System B Top proof bind one record list, so they are
  designated together as a pair. Each Internal proof binds only its own cell.
  - **When the pair is issued (node policy, not consensus).** The node's default is "early A": the
    System A task is issued when the node's Internal tasks are *issued*, not when they verify. The
    Internal cells are fixed at issue time, so the A statement is known then, and the Top's miner is
    designated at the same moment.
  - **What that gives.** The A proof runs alongside the two Internal proofs and the Top proof, a
    window of about two B node proofs. Only an Internal reissue voids the A proof. A switch restores
    the stricter policy, which issues the pair after the Internals verify.
- **Measured size effect in the reference prover** (0.5.0 to 0.5.1, built shape):

  | Node kind | Main AND rows | Proof bytes |
  |---|---|---|
  | Internal proofs | unchanged | 775,792 → 769,936 (sub); 775,024 → 775,504 (merge) |
  | Top proofs | +583 (about 0.2 %) | 774,832 → 771,856 (sub); 772,240 → 777,136 (merge) |

  The public layout, the slots and the stated sizes are unchanged. The byte differences are
  per-proof noise.
- **System A:** no program or key change. Only the node digests move.
- **System B:** new constraints binding the record cells. All four node keys are new, and every
  0.5.0 node proof is void.

What a task now carries: an Internal task (internal-0 or internal) its prover's 32-byte cell `c` (the
cell of its payout script, or zero; zero on a merge of one); a Top task (top-0 or top) the node's four
cells, of which `c_1` and `c_2` are the cells of the Internal proofs it verifies.

## 2. The job protocol

"The node" is the bundling node; "the contract" is its RPC and stratum-facing calls.

| Topic | The contract |
|---|---|
| Template | `getbundletemplate` returns `{longpollid, ready, tasks:[…]}`; empty `tasks` when there is none. A miner reads `tasks[0]` (or several, with `max_tasks`) and keeps `longpollid` for the next call |
| Chain tip | a task carries no tip; a block cancels nothing by itself. A task ends only when its node is dead or its anchors leave the window (refusal `Dead`), or when its lease expires |
| Unit of work | a task is one proof: `kind` `a_job` (System A 4-to-1), `b_internal` or `b_top` (System B 2-to-1). A `b_internal` proves two of the children (`statement.half`); a `b_top` joins the two internal proofs |
| Filter | `kinds` from `a_job`, `b_internal`, `b_top`; third argument `max_level`; fourth an options object (`longpollid`, `max_tasks`) |
| Submit | one proof a call: `[{task_id, proof}]` or `{task_id, proof_url, proof_sha256}`; two positional proofs are refused |
| Verdict | `{task_id, verdict:"accepted"\|"refused", reason, unlocked}`; reasons `Invalid`, `Unknown`, `Late`, `Dead`, `Duplicate`, `Expired` |
| Latency | `latency {relay_id, miner_id, rtt_ms, transfer_ms, turnaround_ms}`, filled by a relay from its own measurement |
| Payout | every proof has its own record in slot `A`, `I1`, `I2` or `T`: `payout {script, slot, rec, records?, partner?, est_pay}` per task; `rec` is this proof's cell `H_host-rec(Hvar_host-script(script) ‖ LE16(0))` (zero when unclaimed). For an A or Top task, `records` (four cells) must satisfy `H_node-recs(c_A ‖ c_I1 ‖ c_I2 ‖ c_T)` = `statement.cells.attr` |
| Internal statement | a `b_internal` task's `statement.digest` is the Internal statement `E = H_int(… ‖ c)` over its half's leaf digests or child cells and the prover's own cell `c`; `cells.attr` is zero in that task. The miner recomputes `E` from `children`, `half` and its `rec` |
| Pairs | A and Top of a node are one pair with one record list; a reissue of either voids the other (its submit gets `Expired`); a speculative duplicate is a new pair (`payout.partner` names the other task) |
| Pay | per verified proof, by the weights `WORK_A` 4/9/13/17, `WORK_BI_*` 35/41, `WORK_BT_*` 37/41 (provisional); no level multiplier, no pay for a losing duplicate on chain. A task shows `est_pay` and `work` |
| Task fields | `task_id`, `node`, `level`, `class`, `critical`, `statement {digest, cells, children, half}`, `inputs [{name,url,sha256,bytes}]`, `lease {deadline_ms (Unix ms), lease_ms}`, `payout`, `work`; `mode`, `count` and `depth` are read from `statement.cells` |
| Inputs | a list of named blobs, each with its own URL and SHA-256 (a `b_top` needs only the two internal proofs); `getbundleinputs` returns `{task_id, inputs:[{name, sha256, data}]}` |
| Cancel | leases expire; the node withdraws a task itself. There is no cancel call; `bundle.cancel` stays a pool-to-miner message |
| Envelope | JSON-RPC 1.0 and 2.0 are both served |
| Long poll | a `longpollid` hold of up to 60 s, and the `bundlejobs` notice |
| Stratum | `bundle.submit` carries one `[worker, task_id, sha256]`, uploaded to `…/{task_id}/proof` |

The payout, Internal statement and pair rows follow protocol revision 0.5.1 (the System B Internal
and Top circuits change; System A's programs do not); the chain-tip row follows the protocol too. The
rest are interface shapes.

## 3. Tasks and the chain tip

- Jobs carry no chain tip.
- A job is cancelled only when its node is dead: fewer than half of its transfers are still
  unapplied, its anchors leave the 96-block window, or the mode changes.
- A job can also end when its lease expires.
