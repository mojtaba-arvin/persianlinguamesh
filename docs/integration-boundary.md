# VoxPipe integration boundary

## Intended relationship

PersianLinguaMesh is intended as a reusable Persian-language and conversation-processing package or extension built on [VoxPipe](https://github.com/mojtaba-arvin/voxpipe).

This statement records the intended ecosystem relationship only. It does not claim that VoxPipe currently imports, invokes, or depends on a PersianLinguaMesh artifact.

## Decisions still required

- Which responsibilities belong in VoxPipe and which belong in PersianLinguaMesh?
- Is the integration a library dependency, plugin/extension, optional module, or another form?
- Which VoxPipe extension points or contracts are relevant?
- What inputs, outputs, errors, and compatibility guarantees must be defined?
- How should package and VoxPipe versions be aligned?
- What should happen when Persian-specific processing is unavailable or cannot confidently interpret input?
- Does the package need to remain usable independently for tests or other consumers, and under what constraints?

## Boundary rules

Until these decisions are accepted:

- Do not invent public interfaces, module names, function signatures, event schemas, or package metadata.
- Do not add a dependency or alter VoxPipe behavior based only on the concept description.
- Do not represent a hypothetical extension point as an existing VoxPipe capability.
- Keep package scope separate from deployment and hosting decisions.

## Evidence needed before implementation

A future integration proposal should cite the exact VoxPipe extension contract, identify the package boundary, define compatibility expectations, and include tests for the agreed contract.
