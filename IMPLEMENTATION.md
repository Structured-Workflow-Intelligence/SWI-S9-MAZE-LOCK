# Initial reference implementation

Component: `SWI-S9-MAZE-LOCK`

## Responsibility

Defines S9 cycle-state vocabulary. Recovery must begin a new cycle; failed cycles are preserved.

## Initial files

- `src/swi_component/contracts.py`: structural evidence-reference validation.
- `src/swi_component/__init__.py`: public Python interface.
- `tests/test_contracts.py`: standard-library unit tests.
- `pyproject.toml`: package metadata.

## Security boundary

This is a reference implementation, not a production service.

Structural validity does not establish:
- issuer authenticity;
- evidence truth or provenance;
- human approval;
- admission or authorization;
- cryptographic trust;
- permission to execute.

The component has no production authority.

## Required invariants

- DATA != EVIDENCE != ADMISSION != AUTHORIZATION != ACTION
- UNKNOWN != FALSE
- MATCH != PERMIT != EXECUTE
- TESTED != PROVEN
- PROVEN != SEALED
- SEALED != PRODUCTION_AUTHORIZED
- CI_GREEN != SWI_AUTHORIZED

## Next implementation gate

Component-specific requirements, threat models, interfaces and integration tests must be reviewed before adding operational behavior.
