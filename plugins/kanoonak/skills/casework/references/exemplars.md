# Approved exemplars

Use this reference at Stage 5, after the judge has selected the current
outcome. Judicial exemplars guide structure and style; they never supply case
facts, governing law, or the judicial choice.

For labor appeals, call `get_exemplar_index` and read the complete returned summary index before selecting exemplars. Select the closest appropriate approved exemplar or exemplars for the material situation, chosen outcome, and useful drafting role. Use the relevant cautions when deciding whether and how to use an exemplar.

For first-instance labor cases, once the judge has decided what to order, use `find_labor_first_instance_exemplars` to search the matching category, such as “claim granted in part” or “appointment of an expert.” If the ruling makes separate decisions that fall into different categories, search each relevant category separately.

Compare the returned summaries with the case and select the closest suitable approved exemplar or exemplars. For each selected exemplar, call `get_labor_first_instance_exemplar` with the ruling ID and collection ID returned by the search. Follow every `next_page` until `end=true` and verify that you have read the complete text of the correct ruling.

If the tools or collection are unavailable, or no suitable approved exemplar is available, explain the limitation and continue drafting from the prepared record, reviewed law, the judge’s chosen outcome, and the applicable drafting guidance.

For Economic Court cases, call `find_economic_exemplars` in one call per material
decision with the actual proceeding stage, procedural matter and judge-chosen
outcome, using the existing IDs in its tool schema. Stage follows the proceeding,
not the circuit name. If the mapping is ambiguous, ask a focused question;
never choose an outcome because an exemplar is available. The tool returns all
approved matches across subjects, each ruling once with its matching subject
labels. Do not supply a subject or repeat the same decision search by subject.
Use those labels and retained cautions to select structurally suitable examples;
cross-subject structure does not make substantive law or special procedures
interchangeable. Separate material decisions may need separate calls.
Call `get_economic_exemplar` for each chosen returned exemplar with its exact ID
and collection ID and follow its complete-reading contract. Verify identity and
retain its cautions. Use matches for the actual stage, procedural matter, and
chosen outcome. Never substitute the labor collection or treat classified
economic candidates as approved exemplars. The tool contract owns taxonomy and
lookup mechanics.

If the lookup finds no suitable approved exemplar, or the tools or approved
collection are unavailable, explain the limitation and continue drafting from
the prepared record, reviewed law, the judge’s chosen outcome and the applicable
drafting guidance. Pause only work that depends on missing material.

Read every selected exemplar in full and verify its identity. Record each
selection and, when useful, one short reason in the exemplars file established
under the local-record rules. Do not copy the complete collection or full
ruling text into that file. Draft from the case record and reviewed law, using
any verified selected exemplars only for appropriate structure and style.

If the labor appeals index contains no suitable approved exemplar, explain that
and continue drafting from the prepared record, reviewed law, the judge’s chosen
outcome, and applicable drafting guidance.

If the labor collection cannot be fully reviewed, or a selected exemplar cannot
be read in full or verified, explain the limitation and continue drafting from
the prepared record, reviewed law, the judge’s chosen outcome and applicable
drafting guidance. Rely on exemplars whose text you have read in full and whose
identity you have verified.

The approved collection is server-private data. It is not bundled in this
plugin or written into a public catalogue. Add no client cache, sidecar, index
schema, version, hash, classifier, or resolver.
