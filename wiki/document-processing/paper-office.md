# Paper Office

> Sources: Daanish Khazi, Gavin Bains, and Joey Besgen, 2026-09-23
> Raw: [Introducing Paper Office](../../raw/document-processing/2026-12-14-introducing-paper-office.md)

## Overview

Paper Office is a suite of Python packages for agent-assisted manipulation of existing DOCX, PPTX, and XLSX files. It extends familiar libraries while adding typed inspection, guarded edits, package-preserving saves, diffs, and verification intended to reduce silent corruption in brownfield Office documents.

## Packages and safety model

The suite keeps familiar imports: `paper-docx` extends `python-docx`, `paper-pptx` extends `python-pptx`, and `paper-xlsx` extends `openpyxl`. The additions expose hidden package structure as machine-readable data, validate edit targets, preserve unrelated package parts, report bounded changes, and refuse operations that cannot be represented safely. The accompanying skills repository provides agent guidance.

Paper DOCX covers cross-run search, tracked changes, comments and threads, content controls, composition, and reversible redlines. Paper PPTX adds inherited-format inspection, native bullets, guarded slide and shape edits, cross-deck composition, and structural diffs. Paper XLSX adds package-preserving saves, reference-aware structural edits, edit receipts, and LibreOffice-backed recalculation.

## Reported evaluation

Paper Instruments reports 61 tasks across 27 DOCX, 15 PPTX, and 19 XLSX workflows, evaluated across five models. In the reported comparison, Paper packages plus guidance completed 92.5% of 305 trials, compared with 80.7% for upstream packages without skills and 69.5% with Anthropic Office skills. Direct edits to Office ZIP/XML internals appeared in 1.6% of Paper runs, versus 78.7% without skills and 50.5% with Anthropic skills.

These are vendor-reported results from the source’s experimental design, not an independent benchmark. The central claim is narrower and practical: better package-aware software can keep bookkeeping out of the model’s ad hoc wrapper code and improve the reliability of edits to existing Office files.

## See Also

- [Docling](docling.md)
- [Gotenberg](gotenberg.md)
- [Agent Skills Platform](../ai-agent-harnesses/agent-skills-platform.md)
