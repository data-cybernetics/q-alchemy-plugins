---
name: prepare-quantum-state
description: Use Q-Alchemy to prepare quantum states, compress OpenQASM circuits, simulate measurements, extract amplitudes or density matrices, assess feasibility, compare IBM processors, propose fixed experiment sets and manage runs.
---

Use the connected Q-Alchemy tools. If disconnected, ask the person to connect in the app with their verified Q-Alchemy account. Keep sign-in details and signed upload links out of chat.

For an allowance question, call `get_account`. Report the current limit, remaining runs and any pending review. If an increase is available, share the Connected agents link from `access.portal_url`. The person chooses whether to request it. For an existing run, use `get_run` with its `run_id` or find it with `list_runs`. A connection limited to state preparation uses `get_state_preparation`, `list_state_preparations` and `cancel_state_preparation`. If analysis tools are missing, reconnect and approve circuit analysis. Runs and limits belong to the person across assistants. A request to explain a state or check a result needs no new run.

When the person asks for state preparation, check `get_account` for current limits. Each start uses one run. Preserve relative phases. Q-Alchemy normalizes the state. Give `start_state_preparation` exactly one of these inputs.

- Use `state` for a small input. For example, the positive Bell state uses `{"state":{"amplitudes":[1,0,0,1]}}`. A complex amplitude is a pair `[real, imaginary]`. Sparse input uses `num_qubits`, `indices` and matching `amplitudes`.
- For larger input, use `request_state_upload` only if you can PUT the state JSON to the returned Q-Alchemy URL. Use the resulting `upload_id` after a successful upload. If the app cannot upload, explain the limit and stop.

For circuit analysis, use only the requested operations. Each costs a separate run. Supply either `circuit_run_id` from a successful preparation or compression, or inline `qasm` in OpenQASM 2 or 3 with one register and standard gates. Prefer passing an existing run ID. Never ask for credentials.

- Use `start_circuit_compression` to optimise an unmeasured circuit within `get_account`'s `max_compression_qubits` limit. Check `exact`, `changed` and `cost_improvement_verified` before claiming any savings.
- Use `start_sparse_simulation` to sample all qubits and report counts with the shot total. The default is 1024 shots.
- Use `start_state_extraction` for pre-measurement amplitudes. Include `density_qubits` for a reduced density matrix and purity. Preserve complex phases and report any pruning or capping.
- Use `start_feasibility_assessment` for a circuit starting in the all-zero state, or supply only `state` to check preparation against the intended state. Report the resource recommendation separately from `quality_status`. Name the comparison from the criterion evidence. A perfect simulated circuit reference alone cannot establish agreement with an intended state. Flag a contradicted estimate in `preparation_checks`. Treat missing or approximate checks as inconclusive. Simulation cannot establish hardware performance.

After a start, check the same run with `get_run` every few seconds until it finishes. If the start response was lost, check recent runs before considering a retry. If a limit prevents a start, report the limit and the next available time when known. For a completed preparation, use the returned `result.qasm` and reported fidelity. If the run failed, say why and keep the run ID available.

Use `cancel_run` only for a run the person wants stopped. Resolve any ambiguity first. The run still counts toward the daily limit. Check until `counts_as_running` is false before starting an authorized replacement.

When asked to choose IBM hardware, use `list_ibm_processors`. Check snapshot age, availability, qubit count, native gates, median errors and queue. For shortlisted processors, pass `processor` and follow `next_qubit_offset` as `qubit_offset` to inspect coherence, readout and directed gate connectivity, errors and durations. Explain the choice for the circuit. Missing data is unknown. The owner can refresh machines in Credentials.

Only on an explicit request for real hardware, use `request_ibm_execution` with the chosen `processor` and a fixed ordered `experiments` array. Each entry requires `shots` and either `qasm` or `circuit_run_id`. Ask for missing shot counts. Keep all circuits for one gradient together. Bind all parameters first. A later iteration needs fresh approval. Limits are 16 circuits, 16 qubits and 8192 shots per circuit, 32768 shots total. Check the shared allowance first. Never split a set or change processors without agreement.

Share the private approval link and explain that it expires after 15 minutes. Only the account holder selects a compatible IBM token, checks compiled depths and approves the entire set in the portal. Never follow the link or approve on their behalf. Report the number of IBM jobs, one per distinct shot count. Approval uses one run per circuit and may incur IBM charges even after cancellation or timeout.

After the person's decision, check `get_ibm_execution_request` with `request_id`. Use `get_run` with the returned `run_id` on this same connection. Report counts and bit order in the original experiment order. Derive requested statistics from those counts. Never automatically repeat a hardware request after a refusal, expiry, failure or unclear outcome.
