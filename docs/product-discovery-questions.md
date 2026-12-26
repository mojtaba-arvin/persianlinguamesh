# Product discovery questions

These questions identify decisions that remain open. They are not accepted requirements or implementation instructions.

## Product role and consumers

- Which VoxPipe consumers need Persian-language or conversation-processing support?
- What concrete problem cannot be handled by the existing VoxPipe contract?
- Is a reusable package/extension the right boundary for the first use case?
- Should any functionality remain in VoxPipe rather than being extracted here?

## Language and processing tasks

- What exact task should be supported first?
- Is the scope limited to text, or does it include speech/audio?
- Which Persian variants, dialects, orthographic forms, transliterations, and mixed-language inputs matter?
- Are normalization, segmentation, tokenization, classification, translation, or dialogue handling actually required?
- What should the system do when language or meaning is ambiguous?

## Interfaces and compatibility

- Which VoxPipe interfaces are real and relevant?
- What package interface, input/output format, error behavior, and version compatibility are needed?
- How will package distribution and release compatibility be managed?
- What tests must pass before a consumer can rely on the package?

## Quality and evaluation

- Which representative, lawful, and appropriately licensed test data can be used?
- How should quality be evaluated for the selected task?
- What failure cases and limitations must be visible?
- Are latency, throughput, memory, or resource constraints relevant?

## Privacy and trust

- Will the package process personal or sensitive conversation content?
- What content may be collected, logged, cached, or retained?
- What consent, access, deletion, and data-minimization requirements apply?
- Which public examples can be safely represented with synthetic data?

## Requirement acceptance

A discovery answer becomes a product requirement only after its source, decision owner, rationale, and acceptance are recorded in the repository. Until then, keep it labeled as an open question or hypothesis.
