<div align="center">

# QHack 2026: Quantum Coding Championship solutions

**My solutions and write-ups for Xanadu's QHack 2026 coding challenges, written in PennyLane. I entered solo.**

[![Rank](https://img.shields.io/badge/rank-%2334%20of%201%2C652%20teams-0b6e4f?style=flat-square)](docs/RESULTS.md)
[![Top 2.5%](https://img.shields.io/badge/top-2.5%25-0b6e4f?style=flat-square)](docs/RESULTS.md)
[![Solved](https://img.shields.io/badge/solved-22%20of%2023-0b6e4f?style=flat-square)](#challenge-index)
[![Points](https://img.shields.io/badge/points-4%2C800-0b6e4f?style=flat-square)](docs/RESULTS.md)
[![Peak rank](https://img.shields.io/badge/peak%20rank-%232-f2b705?style=flat-square)](docs/RESULTS.md)
<br>
![QHack 2026](https://img.shields.io/badge/QHack-2026-16181d?style=flat-square)
[![PennyLane](https://img.shields.io/badge/PennyLane-0.45-00b4d8?style=flat-square)](https://pennylane.ai)
![Python](https://img.shields.io/badge/Python-3-3776ab?style=flat-square&logo=python&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-pulse%20challenges-a259ff?style=flat-square)
![Team size](https://img.shields.io/badge/team%20size-1%20(max%204)-59636e?style=flat-square)

<img src="screenshots/01_rank_dashboard.png" width="80%" alt="QHack 2026 challenge portal: rank 34 of 1652, 4800 points, 22 of 23 challenges complete">

</div>

## Contents

- [Overview](#overview)
- [Results](#results)
- [Unitary synthesis: the Personal Best challenges](#unitary-synthesis-the-personal-best-challenges)
- [How each challenge was solved](#how-each-challenge-was-solved)
- [Challenge index](#challenge-index)
- [Screenshots](#screenshots)
- [Running a solution](#running-a-solution)
- [Repository structure](#repository-structure)

## Overview

QHack is the yearly quantum programming competition run by Xanadu, the company behind PennyLane. The 2026 coding championship ran from October 16 to 23, 2026. Its 23 challenges unlocked in three groups and were worth 100, 200 or 400 points each. Every challenge is graded on public test cases you can run yourself and on hidden test cases that only the portal runs.

Teams could have up to four members. I competed alone, under the handle `@abuhuraira`.

The challenges covered a wide spread of quantum computing:

| Area | Challenges |
|---|---|
| Variational and optimisation algorithms | Fermionic VQE, Approximation Ratio for QAOA, My First Quantum Neural Network, A Relay of Phases (IQP circuits) |
| Search and Fourier methods | Grover's Little Helper, Playing Period (QFT), The Draft Lottery (phase estimation), The Hidden Subgroup Stage |
| Block encodings and QSVT | Diffuse and Conquer (a diffusion-reaction equation solved with `qp.QSVT`) |
| Quantum machine learning | Building a Quantum Kernel, The Hidden Subgroup Stage, My First Quantum Neural Network |
| Amplitude estimation and Monte Carlo | A Basket of Options (option pricing), Break the Tie |
| Measurement | Implementing POVMs, Keep your Own Score, The Scouting Report, Goal or No Goal? (GHZ parities) |
| Hamiltonians and pulse-level control | Nuclear Magnetic Resonance, Pulse Optimization |
| Compilation and resource estimation | Personal Best (Bronze, Silver, Gold), Same Kit, Different Number, The Salary Cap |

## Results

| Metric | Result |
|---|---|
| Standing | **#34 of 1,652 teams** in the final-day standings (top 2.5%) |
| Challenges solved | **22 of 23**, each one passing both the public and the hidden test cases |
| Points | **4,800** of 5,200 |
| Peak rank | **#2** on the live leaderboard, reached in the first minutes after Group 3 opened |
| Group 2 | all 7 challenges solved within 26 minutes of the group opening |
| Group 3 (final round) | 8 of the 9 challenges solved within 10 minutes of release |
| Unsolved | Personal Best (Gold), see [below](#why-gold-was-left-unsolved) |

The full solve timeline, per-group scores and a leaderboard snapshot are in [`docs/RESULTS.md`](docs/RESULTS.md).

## Unitary synthesis: the Personal Best challenges

Group 3 had a three-tier challenge: compile an arbitrary, Haar-random *n*-qubit unitary into the gate set `{RX, RY, RZ, T, S, H, X, Y, Z, CNOT, GlobalPhase}` as cheaply as possible. Each rotation costs 44, a `T` gate costs 1, everything else is free, and every auxiliary wire doubles the whole cost. The circuit has to match the target to 1e-8 in every entry, global phase included. The baseline is the Quantum Shannon Decomposition, and the tiers ask for a saving at 5 qubits of 5% (Bronze), 20% (Silver) or 60% (Gold).

My Silver solution ([`solution.py`](group-3/0200pts_personal_best_silver/solution.py)) builds a **parameter-optimal** circuit: exactly **4ⁿ − 1 rotations**, which is the dimension of SU(2ⁿ) and so the fewest rotations any exact circuit can use for a generic unitary. At 5 qubits that is 1,023 rotations, a cost of 45,012 against the baseline's 57,024, a saving of **21.06%**. Xanadu's own paper on the subject reaches the same optimum ([arXiv:2603.20376](https://arxiv.org/abs/2603.20376)).

The circuit comes from a recursive cosine-sine decomposition:

```mermaid
flowchart TD
    U["Target unitary U on n wires"] --> CSD["Cosine-sine decomposition on the first wire<br/>U = (L0 ⊕ L1) · CS(θ) · (R0 ⊕ R1)"]
    CSD --> R["Right blocks R0, R1<br/>decomposed recursively on the other wires,<br/>with the first wire as a control"]
    CSD --> M["Middle: multiplexed RZ that absorbs the phases left by R,<br/>then multiplexed RY(2θ) on the first wire"]
    CSD --> L["Left blocks L0, L1 with those phases folded in<br/>decomposed recursively the same way"]
    R --> B["One wire left: multiplexed RZ and RY,<br/>the leftover diagonal is passed up a level"]
    L --> B
    B --> D["Final diagonal: a chain of multiplexed RZ gates and one GlobalPhase"]
    D --> O["Total: 4ⁿ − 1 rotations<br/>CNOT and GlobalPhase cost nothing"]
```

A multiplexed rotation with *k* control wires is written as 2ᵏ plain rotations separated by CNOTs in Gray-code order (`_mux` in the solution), so the only gates that cost anything are the rotations themselves. The step that makes the count optimal is that the diagonal phase left over by each block is never synthesised on the spot: it is moved into the next multiplexed RZ, or into the left block, and paid for once at the end.

### Why Gold was left unsolved

Gold needs a 60% saving, which at 5 qubits means at most 518 rotations. A generic 5-qubit unitary has 1,023 free parameters, and in this gate set only the rotations carry a continuous parameter, so no exact circuit can get there. The only way below the floor is to replace rotations with cheap `T`-gate approximations, and every construction I found either cost more than 44 per rotation at 1e-8 accuracy, produced a mixed state instead of a unitary, or needed far more than the 8 wires allowed. None of my Gold submissions passed. I left it unsolved rather than submit something I could not verify, and reported a grader issue raised on the PennyLane forum to the organisers. The full argument, with references, is in [`docs/GOLD_IMPOSSIBILITY.md`](docs/GOLD_IMPOSSIBILITY.md).

## How each challenge was solved

Every challenge folder holds the problem statement and one self-contained Python file. The file is the official template with my code filled in, and it ends with the public test cases, so running it reproduces the local check I did before submitting.

```mermaid
flowchart LR
    P["problem.md<br/>statement from the portal"] --> S["solution.py<br/>template plus my code"]
    S --> T["Public test cases<br/>run() then check()"]
    T -- "Wrong Answer or Runtime Error" --> S
    T -- "Correct!" --> Sub["Submit on the QHack portal"]
    Sub --> H["Hidden test cases"]
    H -- "fail" --> S
    H -- "pass" --> Pts["Points on the leaderboard"]
```

## Challenge index

### Group 1 (opened 2026-10-16 14:00 UTC)

| Challenge | Points | Topic | Status | Folder |
|---|---|---|---|---|
| Goal or No Goal? | 100 | GHZ state and its parity checks | Solved | [`goal_or_no_goal`](group-1/0100pts_goal_or_no_goal/) |
| Playing Period | 100 | Quantum Fourier transform | Solved | [`playing_period`](group-1/0100pts_playing_period/) |
| The Draft Lottery | 200 | Phase estimation on a superposition of eigenvectors | Solved | [`draft_lottery`](group-1/0200pts_draft_lottery/) |
| The Hidden Subgroup Stage | 200 | Hidden subgroup problem applied to classification | Solved | [`the_hidden_group_stage`](group-1/0200pts_the_hidden_group_stage/) |
| Fermionic VQE | 200 | Variational quantum eigensolver | Solved | [`vqe_fermionic`](group-1/0200pts_vqe_fermionic/) |
| Grover's Little Helper | 400 | Grover search | Solved | [`auxiliary_grover`](group-1/0400pts_auxiliary_grover/) |
| Diffuse and Conquer | 400 | Block encoding and QSVT for a diffusion-reaction equation | Solved | [`diffuse_and_conquer`](group-1/0400pts_diffuse_and_conquer/) |

### Group 2 (opened 2026-10-19 18:00 UTC)

| Challenge | Points | Topic | Status | Folder |
|---|---|---|---|---|
| Building a Quantum Kernel | 100 | Quantum kernel methods | Solved | [`building_quantum_kernel`](group-2/0100pts_building_quantum_kernel/) |
| Keep your Own Score | 100 | Expectation values computed from raw samples | Solved | [`keep_your_own_score`](group-2/0100pts_keep_your_own_score/) |
| The Scouting Report | 100 | Recovering a qubit state from Pauli expectation values | Solved | [`scouting_report`](group-2/0100pts_scouting_report/) |
| A Relay of Phases | 200 | IQP circuits | Solved | [`a_relay_of_phases`](group-2/0200pts_a_relay_of_phases/) |
| Nuclear Magnetic Resonance | 200 | Time evolution under a parametrized Hamiltonian | Solved | [`nuclear_magnetic_resonance`](group-2/0200pts_nuclear_magnetic_resonance/) |
| A Basket of Options | 400 | Quantum Monte Carlo pricing of a two-asset option | Solved | [`a_basket_of_options`](group-2/0400pts_a_basket_of_options/) |
| Approximation Ratio for QAOA | 400 | QAOA for minimum vertex cover | Solved | [`qaoa_approx_ratio`](group-2/0400pts_qaoa_approx_ratio/) |

### Group 3 (opened 2026-10-22 00:00 UTC)

| Challenge | Points | Topic | Status | Folder |
|---|---|---|---|---|
| My First Quantum Neural Network | 100 | Encoding and trainable blocks of a QNN | Solved | [`my_first_qnn`](group-3/0100pts_my_first_qnn/) |
| Personal Best (Bronze) | 100 | Unitary synthesis, 5% under the Shannon baseline | Solved | [`personal_best_bronze`](group-3/0100pts_personal_best_bronze/) |
| Same Kit, Different Number | 100 | Global phase and gates that differ only by it | Solved | [`same_kit_diff_number`](group-3/0100pts_same_kit_diff_number/) |
| Break the Tie | 200 | Amplitude estimation with `qp.QuantumMonteCarlo` | Solved | [`break_the_tie`](group-3/0200pts_break_the_tie/) |
| Personal Best (Silver) | 200 | Parameter-optimal unitary synthesis, 21.06% saving | Solved | [`personal_best_silver`](group-3/0200pts_personal_best_silver/) |
| The Salary Cap | 200 | Resource estimation from a runtime budget | Solved | [`salary_cap`](group-3/0200pts_salary_cap/) |
| Personal Best (Gold) | 400 | Unitary synthesis, 60% saving | Not solved ([why](docs/GOLD_IMPOSSIBILITY.md)) | [`personal_best_gold`](group-3/0400pts_personal_best_gold/) |
| Implementing POVMs | 400 | A generalized measurement through an auxiliary qubit | Solved | [`povm_implementation`](group-3/0400pts_povm_implementation/) |
| Pulse Optimization | 400 | Pulse programming with `qp.evolve` | Solved | [`pulse_programming`](group-3/0400pts_pulse_programming/) |

## Screenshots

Taken from the QHack challenge portal during the event. The team code is hidden.

| | |
|---|---|
| ![Group 3 challenge cards, all completed except Personal Best (Gold)](screenshots/05_challenges_group3.png) | ![The submissions list](screenshots/06_submissions.png) |
| **Group 3.** Eight of nine challenges completed, Gold marked as attempted. | **Submissions** as recorded by the portal, with the incorrect Personal Best attempts at the top. |
| ![Team page with one member](screenshots/02_team.png) | ![Group 1 challenge cards](screenshots/03_challenges_group1.png) |
| **Team page.** Teams of 1 to 4 were allowed; this one has a single member. | **Group 1** challenges. |

Each challenge also has a screenshot of its portal card and statement in [`screenshots/challenges/`](screenshots/challenges/).

## Running a solution

The solutions were written against PennyLane 0.45.1. Two of them (Nuclear Magnetic Resonance and Pulse Optimization) also need JAX, and A Basket of Options uses SciPy.

```bash
pip install pennylane==0.45.1 scipy jax
python group-2/0100pts_building_quantum_kernel/solution.py
```

Each file prints one line per public test case, `Correct!` when it passes. The hidden test cases are not public, so they cannot be run here.

## Repository structure

```
qhack-2026-solutions/
├── group-1/                       7 challenges, opened 16 Oct
│   └── 0100pts_goal_or_no_goal/
│       ├── problem.md             challenge statement, points, submission status
│       └── solution.py            template + solution + public test cases
├── group-2/                       7 challenges, opened 19 Oct
├── group-3/                       9 challenges, opened 22 Oct (final round)
├── docs/
│   ├── RESULTS.md                 standing, solve timeline, leaderboard snapshot
│   └── GOLD_IMPOSSIBILITY.md      why exact synthesis cannot reach the Gold tier
└── screenshots/                   portal dashboard, team, challenge lists, submissions
    └── challenges/                one screenshot per challenge
```

Folder names start with the point value, so each group lists from easiest to hardest.

---

<sub>Problem statements and challenge templates © Xanadu, reproduced here for study after the event closed. Leaderboard data comes from snapshots taken during Group 3 (22 Oct 2026).</sub>
