# Interim Research Artifact Notice

**Applies to:** GitHub releases v1.0.0 and v1.0.1, and Zenodo record 10.5281/zenodo.24614371 (version 1.0.1). Items marked (1.0.1) concern material that appears only in version 1.0.1.

A review of this research artifact and its accompanying documentation has identified statements that require correction or clarification. Updated documentation is being prepared. The review was carried out by the authors; it is not independent peer review.

## 1. Status under verification
Statements concerning manuscript submission and peer-review status, including "under review", "submitted" and a reference to a "submission version", are being verified. This artifact should not be treated as a peer-reviewed publication.

## 2. Inaccurate statements
* A source-code description states that every application table is read. The database reader can omit tables or rows without reporting the omission.
* (1.0.1) The injected-fault summary states that response-only oracles missed all response-conformant rejections. For fault FI-1, the released response-only result file reports the same violation as the full configuration. The response-only comparison applies to four faults, FI-2 to FI-5.
* The archive notes list per-run result folders and manuscript files among the contents. The releases do not contain them. The reproduction instructions also rely on files that are absent; for example, the manuscript-checking script cannot run from these releases.
* The validation script is described as reproducing every root cause. It checks an earlier list of causes, not the four reported in the released summary file.
* (1.0.1) The changelog states that `CITATION.cff` was updated. The file is identical in versions 1.0.0 and 1.0.1.

## 3. Claims not supported by the available records
* That the testing relations were fixed, or frozen, before the target systems were selected. No dated record establishes this, and relation definitions and control rules changed during development.
* That the harness never reads or edits target source code, as a general statement. The records do not show how configuration was prepared for some evaluated systems, and separate fault-injection scripts modify target source code by design.
* That results described as "independently" checked were checked by an independent person. The checks did not use the tool's engine code, but no independent person has reproduced or adjudicated the results.
* That the complete raw measurements are archived separately. The release gives no identifier for such a deposit, and none has been identified in the review so far.
* That the artifact is a complete replication package. Per-run results for the evaluated systems are not included; results for those systems appear mainly as summary values, with some re-check material.

## 4. What has been checked against saved files
These are consistency checks. They do not validate the research design or its conclusions.
* The released summary file records, for five evaluated systems at the published seed, 75 executed follow-up tests and 46 failing tests grouped into four observed behaviours, with no failure detected only through an observed database change. These totals agree with unpublished project records. They were not recomputed from per-run files in this review, and those files are not in the releases.
* (1.0.1) In the released result files, the full configuration reports each of the five constructed faults through its database rule. For FI-2 to FI-5, the response-only configuration does not report the injected fault, although the FI-4 and FI-5 runs report other violations. The faults were written to match particular relations and do not indicate how often such faults occur.
* (1.0.1) The waiting-window values for 0.25 to 2.0 seconds agree with the released result files. Result files for the 0-second row are not included.
* (1.0.1) The summary totals for five repeated Schemathesis runs were reproduced from logs retained by the author, using the project's counting script. The logs are not released, so readers cannot reproduce these totals from this artifact.

## 5. Unresolved limitations
* **Database observation.** An absence of observed database changes does not establish that no database changes occurred. Observation may be incomplete, even within its intended scope, without reporting this. The available records do not show whether this affected any reported result.
* **Design and selection.** The evaluation was exploratory. One evaluated system, `booking`, is outside both sampling frames and had been used in an earlier pilot. Some candidate systems have no recorded outcome.
* **Validation.** No independent person has adjudicated the results. No third-party software finding described in this artifact is presented as confirmed by the maintainers of that software.
* **Reproduction.** The released materials are incomplete, and several scripts cannot be run from them.
* **Licensing.** The statements about the licence for data are inconsistent between the README and Zenodo and have not yet been resolved.

## 6. Use of generative AI
I, Albin Joseph, take responsibility for this work together with my co-author, Algin Joseph. We used generative AI tools (OpenAI Codex and ChatGPT; Anthropic Claude Code and Claude Sonnet 5.5; and Google Antigravity (Gemini)) for manuscript editing only: language, readability and structure, and LaTeX and document formatting. The study design, the implementation of the fault injections and the test suite, the execution of the experiments, the judgement of results and the interpretation of the data are the work of the authors. The tools are not listed as authors. The authors reviewed every edited passage against the underlying artifacts and take full responsibility for the content of the manuscript. The authors' own checks are not independent third-party review.

Earlier releases (v1.0.0 and v1.0.1) predate this statement. Algin Joseph and I are responsible for the content of this notice.

## Records and next steps
The original release history, DOI records and research artifacts are being retained to support transparency and traceability. This notice does not change any earlier release or result file. A versioned correction is planned. It is intended to list the affected claims and the basis for each correction, and to state where supporting records are not public.
