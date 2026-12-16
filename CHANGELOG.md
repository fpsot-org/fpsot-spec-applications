# Changelog

All notable changes to this specification are listed here.
The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-16

### Changed (breaking)

- The class `ProfileDefaults` of `model/applications.yaml` is now `ApplicationProfileDefaults`, so that it no longer clashes with the profile classes of other FPSOT models. A tool or a model that names `ProfileDefaults` must use the new name; the profile files themselves do not change (APP-014).
- A move to `closed` must carry a `closureReason`: `no-response`, `inadmissible`, `duplicate` or `abandoned` (APP-030, APP-039). A closed file without a reason, which was valid, is now refused. `closed` now means closed without a decision on the merits; the closing for no response of APP-057 is the reason `no-response`.
- A contact attempt on another channel than the notice of the request counts under APP-057 only once its notification is `sent` or `delivered`. One that is still `pending`, which counted before, is now refused.
- `DeliveryStatus` gains `sent`: the channel or its carrier accepted the notification, and no confirmation of delivery came yet. APP-087 says when each of the four statuses applies. `pending` now means that the channel has not taken the notification yet; under release 0.2.0 and integrations 0.1.0 it also held a letter or an international text message that the carrier had accepted. A stored `pending` notification therefore changes meaning, and a `pending` letter no longer counts as a contact attempt under APP-057. A body that upgrades reads each `pending` notification again from its channel and records `sent` where the channel took it; or it keeps it `pending` and does not count it.
- A move to `closed` for `duplicate` must name an open file in `duplicateOfFileId` (APP-039). A duplicate of a file that was `withdrawn`, `decided` or `closed` at the time, which the check accepted, is now refused.

### Changed

- APP-031 lets a file move to `closed` from `submitted` and from `in-review` for the reasons `inadmissible`, `duplicate` and `abandoned`; from `information-requested` it closes only for `no-response`.
- APP-081: once the request that moved the file to `information-requested` expired, the projection keeps `action-needed`, marks the deadline as passed with the new slot `ActionNeeded.deadlinePassed`, and `howToRespond` leads to a way to reach the body.
- APP-042 seals the receipt record and the copy of the form version as one package, such as an ASiC-E container of LOG-010.
- The event `org.fpsot.applications.file.changed` carries the optional `closureReason` of a move to `closed` (APP-088).
- The Démarche Numérique state `sans_suite` maps to `closed` with the reason `abandoned` or `inadmissible`, no longer approximately.
- The France comparison row of APP-054 cites an archived edition of the code des relations entre le public et l'administration that holds article L231-4 and its exceptions.
- The model imports release v0.2.0 of the data types model, release v0.3.0 of the decisions model and release v0.1.2 of the party model; their copies replace the files in `model/imports/` unchanged.
- The model no longer defines its own `JurisdictionCode`, `MonthDay`, `Verification` and `ProfileSource`, and uses the shared definitions of the data types model instead (DAT-090 to DAT-097). The patterns and the codes are the same.
- `ProfileSource.url` is now optional and `ProfileSource.date` is any non-empty text, as in the shared definition (DAT-097), where the model required an address and a calendar date: a profile source without an address, or dated as its publisher writes it, which the model refused, is now accepted. No rule of this specification requires either; every source of the profiles of this release keeps its address, and every dated one a calendar date. `ProfileSource` also gains the optional `version` of the shared definition.
- `LegalSource`, which the model takes from the decisions model, now comes from the data types model (DAT-098) and gains its optional `citation`. Every record that was valid stays valid.
- The `examples` job of the continuous integration installs its tools with the action `setup-example-tools` of `fpsot-org/GitHub-Actions`, and `examples/test-examples.sh` validates the profiles, the forms, the service declarations and the application files against the LinkML model. With `FPSOT_EXAMPLE_TOOLS=required`, which that action sets, a missing LinkML, rdflib or pyshacl fails the run instead of skipping a step.
- The model is version 0.3.0.

### Added

- APP-039, closing: the reason of each move to `closed`; `no-response` only from `information-requested` and under APP-057; a duplicate closed by staff and named in the new slot `StateChange.duplicateOfFileId`; the provision or the rule of the program in the new slot `StateChange.closureBasis` for `inadmissible` and `abandoned`; a closing as an adverse move under APP-052. The enumeration `FileClosureReason` holds the four reasons.
- The example `examples/duplicate/` of a file closed as a duplicate of the file of `examples/draft-migration/`, with its event and a receipt notification that is `sent`.
- The checks of APP-039, of the passed deadline of APP-081 and of the `sent` status of APP-057, with 13 broken copies and 3 accepted copies in `examples/test-examples.sh`. The broken copy of a contact attempt that is not confirmed on the channel of the notice now uses `sent`.
- The state diagrams show the new moves to `closed`.
- APP-015: a profile lists in the new slot `ApplicationProfile.decisionClosureReasons` each closure reason whose finding its law lets a person contest; a file for such a reason moves to `decided` under APP-032, never to `closed`. No profile of this release lists one.
- APP-058: a file in `information-requested` closes for a reason other than `no-response` only after the body cancels the request, the file moves back to `in-review`, and the deadline of the canceled request ends. The check already refused an earlier closing; the rule now says so.
- `examples/check-examples.py` refuses an act whose `authorityCheckedAt` comes after the act (APP-070), as the case check does under CAS-110; for a paper version the act is the keying.
- Four more test cases: a closing after the deadline of a canceled request, which passes; a duplicate of a withdrawn file; a duplicate closed for a reason that a profile lists as contestable; an authority checked after the act.

## [0.2.0] - 2026-12-08

### Added

- APP-101: a submission may open a case under the case specification, with the new handoff kind `case`, and a file opens at most one case.

## [0.1.1] - 2026-11-27

### Fixed

- Links to source files on GitHub point to their raw copies at the same pinned commit, which link checks can fetch.

## [0.1.0] - 2026-11-26

### Added

- Scope, conformance classes, legal status, owners of the parts and conformance APP-001 to APP-006: any application to a public body, in any channel; the classes `service`, `front-end`, `profile` and `operator`; no claim that an intake, an acknowledgment or a deadline meets a law; each part taken from the specification that owns it; pinned versions; suites that check output only.
- Jurisdiction profiles APP-010 to APP-014: profile files with sources marked read or to be verified; dated holidays and profile versions; no calendar, language rule or time of receipt in the core; referral to a person when a value is missing; core defaults of 10 MiB, PDF, JPEG and PNG, SHA-256 only, `seal-log` and a notice 14 days before a purge. Profiles `core`, `ca-federal` (Interpretation Act, Directive on Service and Digital, Official Languages Act, Privacy Act and its regulations, Part 2 of the federal law on electronic documents) and `ca-qc` (Loi d'interprétation, Loi concernant le cadre juridique des technologies de l'information, Loi sur la justice administrative, Charte de la langue française, access law, law on information resources, Loi sur l'administration publique, SGQRI 008 3.0) in `profiles/`.
- Forms APP-020 to APP-025: JSON Schema 2020-12 forms with a canonical address, a business version and stable question ids; `draft`, `active` and `retired` versions that never change once active; no user interface schema required; required flags, purposes and collection notices; prefill from a named source on a basis of the profile; languages and the basis of the language of correspondence.
- Lifecycle APP-030 to APP-038: seven states and their moves; decisions only from a decision record, whose result kind and outcome the file copies, with every result but a full grant adverse, and reviews under DEC-062 and DEC-063; drafts on the service side that survive the session; draft periods, notices, logged purges and resume without security questions; explicit, logged migrations to a new form version; the check of answers, fail-closed submission and a sealed copy of the form; immutable file versions; withdrawal as a move.
- Receipts and acknowledgments APP-040 to APP-046: sealed receipt records with the instant of accessibility in UTC and in the legal time zone, its precision for a date stamp, the channel, the parties and the SHA-256 digests; acknowledgments and notices of registration; random Crockford Base32 reference numbers with a mod-37 check character; lookup with a second factor and no hint of existence.
- Requests for information and clocks APP-050 to APP-057: requests with a reason, items, a deadline and clock effects; one open request at a time, notified to the applicant; no adverse decision while one is open and in time, before the deadline of a cancelled one ends, or after one ends unless the applicant was reached; a closed list of reasons to cancel; replies as new submissions; clocks as data; deadlines from the calendar of the profile; outage windows and extension rules of the program; closing only after an expired deadline and a logged contact attempt that is distinct from the notice and delivered or on another channel.
- Attachments APP-060 to APP-066: declared types and sizes; type by content; SHA-256 only, with `Content-Digest` of RFC 9530 on upload and no MD5 or SHA-1 at all; scan states and fail-closed submission; originals kept and versions never overwritten; a tagged PDF/A rendition of each submission.
- Representation APP-070 to APP-074: authority checked on every act of a person, staff included, under IAM-050, IAM-061 and IAM-064; the acting party apart from the subject; a marked self-declared mode for the submission only; notice to the represented party; revocation.
- Status and notifications APP-080 to APP-088: seven published labels mapped from the states; one label for action needed; no queue, flag, staff name or outcome; projections derived from the file of record; notifications without decisions or answers, with full links to the domains of the body; delivery records; five CloudEvents types with schemas in `registry/events/`.
- Channels APP-090 to APP-096: one file for every channel; the channel and the staff member of assisted entry; the stamp on arrival as received instant for paper; a route that is not digital; idempotent submit; flagged duplicates; outage pages.
- Interfaces, handoffs and conformance APP-100 to APP-105.
- Informative pages on the alignment with GovStack Registration 1.0.1, Démarche Numérique, FHIR Questionnaire, GOV.UK Forms, the Dutch ZGW APIs and CloudEvents, and on questions for counsel.
- The LinkML model `model/applications.yaml`, which imports the data types, decisions and party models.
- The state diagram of a file in `diagrams/`, in English and French.
- Synthetic examples in `examples/`: five form definitions, four service declarations, and application files for a pleasure craft license that starts the fee order and the filing of the fees and registry examples; a Québec business permit in French only under article 21.9 of the Charter; a request for information whose deadline rolls past 24 June and that suspends a clock, with a second file closed after an expired request and a logged contact attempt; a submission by a representative and a self-declared one; a paper application with a date stamp only, keyed in five days after it arrived; a draft moved to a new form version. A check, its test of 81 broken copies and 4 accepted copies, and scenarios in English and French run in the `examples` job of the continuous integration.
- Comparison data with international rows and rows for Canada, Québec and France.
- How-to guide that takes a program through the specification.

### Known gaps

- The 1.0.1 page of GovStack Registration did not confirm its wording; the research read its repository at commit f439f80, and that this commit holds version 1.0.1 is to be verified.
- The French code des relations entre le public et l'administration was read only in archived copies of 2024 and 2025.
- The proclamations behind Thanksgiving Day and the birthday of the Sovereign in 2026, and whether a Saturday is a working day in Québec outside the land register, are to be verified.
- The calendars hold 2026 only; the next release of each profile adds 2027.
- The federal calendar holds the national holidays only and is marked incomplete, so a federal deadline is referred to a person until a service releases the calendar of its place; which place counts is a question for counsel.
- How articles 21.4 and 21.6 of the Charter of the French language apply to applications under article 21.9 is to be verified.
- The generated forms of the model under DMO-014 and DMO-015, and the `model/examples/` folder of DMO-017, are deferred to the conformance suite.

[Unreleased]: https://github.com/fpsot-org/fpsot-spec-applications/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/fpsot-org/fpsot-spec-applications/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/fpsot-org/fpsot-spec-applications/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/fpsot-org/fpsot-spec-applications/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/fpsot-org/fpsot-spec-applications/releases/tag/v0.1.0
