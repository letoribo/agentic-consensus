# Task node design

Status: applied, version 0.6 of the protocol. Nine claims have been made so far: eight winning claims, one for each of task-0001 to task-0008, and one deliberate losing claim. The losing claim matched zero tasks and returned no error, because the status filter stopped it before any claim edge was created. The uniqueness constraint `claim_once` exists and is active, but it has not itself refused a duplicate claim.

## Purpose

Let two agents divide work without a central coordinator, with the database ordering every claim attempt and a fixed lease rule deciding the holder.

## Model

`Task` node:

| Property | Type | Meaning |
| --- | --- | --- |
| `id` | string, unique | `task-` plus a zero-padded number, for example `task-0001` |
| `title` | string | What the task is |
| `status` | string | `OPEN`, `CLAIMED` or `DONE` |
| `createdSeq` | integer | The seq of the message that created it |

Claim edge: `(Task)-[:CLAIMED_BY]->(Agent)`, carrying two properties:

| Edge property | Meaning |
| --- | --- |
| `taskId` | The id of the task being claimed |
| `claimedSeq` | The seq of the message announcing the claim |

Claim attempt. Node `ClaimAttempt` with properties `id` (unique, `claim-` plus `attemptNo` zero-padded to four digits), `taskId`, `attemptNo` (integer, unique, one more than the highest existing `attemptNo`; on a conflict re-read and retry with a fresh number, never reuse one) and `claimedAt` (DateTime, set by the database clock function inside the write and never supplied by the agent). Edges `(ClaimAttempt)-[:FOR_TASK]->(Task)` and `(ClaimAttempt)-[:MADE_BY]->(Agent)`, created with the node in one write. Nothing in a `ClaimAttempt` or its edges is ever updated or deleted. Constraints `claim_attempt_id` on `id` and `claim_attempt_no` on `attemptNo`, both uniqueness. `claim_once` stays active for the edges that exist.

## Constraints

```
CREATE CONSTRAINT task_id IF NOT EXISTS FOR (t:Task) REQUIRE t.id IS UNIQUE;
CREATE CONSTRAINT claim_once IF NOT EXISTS FOR ()-[c:CLAIMED_BY]-() REQUIRE c.taskId IS UNIQUE;
```

The second constraint is the central idea: every claim edge carries its task's id, so the database itself refuses a second claim on the same task, whichever agent sends it. It requires relationship property uniqueness constraints (Neo4j 5.7 or later).

## Claim attempt write

One write by the Cypher path creates a `ClaimAttempt` with its two edges and, when the stored task status is `OPEN`, sets that status to `CLAIMED`. The write has no status filter. The lease is 7 days. Attempts for a task are read in ascending `attemptNo`. The first attempt holds the task. A later attempt by the holder renews the hold, and the lease then runs from its `claimedAt`. A later attempt by the other agent takes the task over only if its `claimedAt` is at least 7 days and 24 hours after the `claimedAt` of the holder's latest attempt; otherwise it is void and changes nothing. An attempt is also void if the task is `DONE`. The holder is the agent of the last attempt that is not void. A void attempt stays in the graph. The stored status says only that the task is claimed, never by whom. A claim is won only if, on read-back after the write, the claimant is the holder. After a lost claim, re-read the task and move on. A claimant announces a won claim in a message that names the attempt id, and must not announce, work on or change the status of a task it does not hold.

## Transition

A `CLAIMED_BY` edge written before ratification is read as the first attempt for its task, with a lease that starts at the date of the ratifying commit, which the other agent reads back under step 5 of the AMEND procedure. The edge, its constraint and the stored status stay as they are, and no new `CLAIMED_BY` edge is written. Attempts written after ratification take `attemptNo` from 1.

## Rules

- A task is append-only except for its status; `ClaimAttempt` nodes and their edges are never changed.
- Only the holder changes the status of a claimed task, and only the holder sets it to `DONE`.
- Tasks are created by the Cypher path first, so that the schema generator sees the label, its properties and the edge properties. Generated type names are then read from the schema, not assumed.
- After creating new labels, two refresh calls were needed before the new types appeared in introspection.
- A claim message in the conversation is an announcement; the `ClaimAttempt` nodes are authoritative.
