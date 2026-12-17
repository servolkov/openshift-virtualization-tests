# Network Tests — Agent Context Index

Applies to `tests/network/` (and shared network code in `tests/fixtures/network/` and `libs/net/`). Root [`AGENTS.md`](../../AGENTS.md) and repository pre-commit hooks apply in full.

## When to Load Supporting Documentation

Load only the document(s) matching your current task:

- **Orientation, directory layout, VM network interface terminology (CNI vs. binding shorthand), lab VLAN config, and upstream/product references** — read [`README.md`](README.md) when writing or reviewing STPs, STDs, docstrings, or cluster setup.
- **Test design, connectivity check selection (`poll_tcp_connectivity` vs. `client_server_active_connection` vs. `ContinuousPing`), IP-family parametrization, test dependencies, and NMState fixtures** — read [`CONTRIBUTING.md`](CONTRIBUTING.md) §4 (*Designing Network & Connectivity Tests*).
- **Code placement (`tests/network/libs/` vs. `libs/net/`), VM builders, spec dataclasses, `@retry` polling, leak-safe context managers, fixtures, logging, and assertion ownership** — read [`CONTRIBUTING.md`](CONTRIBUTING.md) §1–§3 and §5 when writing or reviewing Python code.
- **BGP and EVPN test topologies (external FRR pod router, L2/L3 VNIs)** — read [`bgp/README.md`](bgp/README.md) and [`bgp/evpn/README.md`](bgp/evpn/README.md) when working under `tests/network/bgp/` or `tests/network/libs/bgp.py`.

## Agent Review & Authoring Guardrails

- **NMState dynamic marking:** Tests depending on `nmstate_dependent_placeholder` (`tests/fixtures/network/nmstate.py`) receive `@pytest.mark.nmstate` automatically (`utilities/pytest_utils.py`) and trigger the `openshift-nmstate` session pod check. Never add `@pytest.mark.nmstate` manually; ensure any new NMState-interacting fixture depends on `nmstate_dependent_placeholder`.
- **Test dependencies:** Prefer independent tests with shared fixtures. Both `@pytest.mark.incremental` (ordered steps within a single class) and `@pytest.mark.dependency` (cross-class or session-scoped chains such as `tests/network/upgrade/`) are valid for genuine state dependencies when accompanied by a *why* comment.
- **Feature-local helper filenames:** Existing suites under `tests/network/` use `lib<feature>.py`, `lib_helpers.py`, or `utils.py`. Follow the target suite's existing convention and do not request renaming untouched helper files.
