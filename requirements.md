# Research prototype requirements

Status: **draft, not approved**. This baseline describes the research-only system in [devplan.md](devplan.md); it is not a clinical specification or evidence of regulatory compliance.

## Scope and decisions

The proposed system consists of a pump-free microfluidic cartridge, optical fixture and camera, Jetson Orin Nano edge computer and paired mobile app. The initial optical mode is brightfield. Intended analyte, sample, assay, users, environment, operating limits, performance thresholds and regulatory classification remain undecided. Patient samples, diagnostic reporting and clinical decisions are outside the current scope.

Owners and reviewers are not yet assigned. Requirements marked **TBD** need approved limits or decisions before their verification can pass; candidate behaviors below do not imply that they have been implemented or verified. Reassess the requirements, risks and safety classification when intended use is defined.

## Stakeholder requirements

| ID | Requirement | Rationale | Verification and acceptance |
| --- | --- | --- | --- |
| STK-01 | A researcher shall be able to capture and review an image from a cartridge using a local reader and mobile app. | Enable repeatable bench evaluation. | Demonstrate a complete acquisition and review on the integrated system; the displayed image and run ID match the saved record. |
| STK-02 | The system shall visibly distinguish valid prototype output from invalid or review-required runs. | Prevent acquisition or inference failures from appearing successful. | Exercise one valid, one invalid and one review-required run; each displays its specified state and a failed run has no normal result. |
| STK-03 | A researcher shall be able to trace a run to the cartridge identifiers and reader configuration recorded for it. | Support repeatability and lot investigation. | Retrieve a saved test run and compare its stored identity and configuration with the test input and device configuration; all required fields match. |
| STK-04 | The prototype shall identify itself as research use only and shall not present output as a diagnostic or clinical decision. | Intended use and validation are not established. | Inspect the mobile acquisition and result views and exported record: each identifies research use, and none contains a diagnostic decision or claim. |
| STK-05 | The system shall preserve invalid or interrupted run outcomes for review rather than silently reporting success. | Make operational failures visible and investigable. | Inject an acquisition failure and an interruption; after recovery, retrieve each affected run with its failure/interruption state or a recorded recovery event, and confirm neither is shown as successful. |

## System requirements

Each requirement is a proposed verification target. Hardware-, assay- and security-dependent tests require a representative, versioned configuration and documented procedure.

### Cartridge and optics

| ID | Requirement | Rationale | Verification and acceptance |
| --- | --- | --- | --- |
| SYS-CAR-01 | The cartridge design shall include an inlet, a vent, a pump-free flow path, an assay region, an optical window and a feature that fixes the intended insertion orientation. | Establish a repeatable cartridge-to-reader interface. | Inspect the controlled CAD and drawing against the approved interface specification; every listed feature and its interface dimensions are present. Fluid behavior requires separate physical verification. |
| SYS-CAR-02 | The cartridge shall carry optical reference fiducials whose nominal geometry and position relative to the assay region are specified in the controlled design. | Allow orientation and image registration checks. | Inspect the design: fiducial geometry, coordinates and tolerances relative to the assay region are documented. |
| SYS-CAR-03 | Cartridge fill, leakage and registration repeatability shall meet approved limits across the defined operating envelope. | Unacceptable flow or positioning can invalidate measurements. | Test representative cartridges and lots using a preapproved sampling and measurement protocol; all acceptance rules meet the approved limits. Limits, sample sizes and envelope: **TBD**. |
| SYS-OPT-01 | The fixture shall position the cartridge and shield the imaging region from ambient illumination within approved limits. | Reduce positioning and lighting variation. | Measure placement repeatability and ambient-light influence across the specified envelope; results meet approved limits. Limits and envelope: **TBD**. |
| SYS-OPT-02 | The reader shall capture brightfield images using a controlled camera and illumination configuration and save the settings used for each run. | Enable reproducibility and image-quality assessment. | Capture and retrieve a run; its image and saved camera, exposure, gain and illumination settings match the acquisition configuration. Applicable additional settings: **TBD**. |
| SYS-OPT-03 | A missing, expired or out-of-range required calibration shall prevent a normal result and indicate the required operator action. | Avoid results from unverified optical conditions. | Exercise each calibration condition on the target configuration; each run is blocked or marked invalid, identifies the issue and has no normal result. Calibration references, limits and expiry: **TBD**. |

### Edge acquisition, analysis and QC

| ID | Requirement | Rationale | Verification and acceptance |
| --- | --- | --- | --- |
| SYS-EDGE-01 | The initial edge implementation shall acquire and process images locally on a Jetson Orin Nano ARM64 configuration. | Establish the requested deployment baseline. | On the documented target board, capture an image and produce a local processing record without a remote inference service; record board, OS and runtime versions. |
| SYS-EDGE-02 | The reader shall execute a versioned quantized object-detection or segmentation model locally using the released preprocessing and postprocessing configuration. | Evaluate an edge-capable model with traceable inputs. | On the target board, run a fixed test image through the released pipeline; output conforms to the documented schema and identifies model and processing versions. Model and schema: **TBD**. |
| SYS-EDGE-03 | Before normal output is made available, the reader shall validate required cartridge identity, fiducial registration, image quality and calibration, and shall evaluate inference status and applicable post-inference QC. | Prevent identified bad inputs or processing failures from being treated as normal. | Individually inject each validation failure, inference error and post-inference QC failure; each produces an invalid or review-required state, identifies the reason and prevents normal output. Thresholds and QC methods: **TBD**. |
| SYS-EDGE-04 | The model and image-analysis pipeline shall meet preapproved accuracy, uncertainty, latency and resource limits on the target hardware and held-out evaluation data. | Quantization and device constraints must not silently degrade performance. | Compare quantized and floating-point pipelines on the same locked evaluation set and benchmark the quantized pipeline on the target device; all results meet approved limits. Metrics, limits, dataset and protocol: **TBD**. |
| SYS-EDGE-05 | Camera disconnect, inference failure or insufficient storage shall not produce a normal result; the reader shall report the failure to the app when connected. | Ensure visible failure handling. | Inject each fault during a run; confirm no normal output is available and the connected app shows the relevant failure. |
| SYS-EDGE-06 | After an interrupted run or restart, the reader shall not present that run as successfully completed unless its required acquisition, QC and persistence steps actually completed. | Prevent incomplete runs from appearing valid. | Interrupt power during acquisition and persistence in separate tests; after recovery, each run is either demonstrably complete with a consistent record or marked interrupted/invalid, with no fabricated result. Recovery mechanism: **TBD**. |

### Identity, records and mobile workflow

| ID | Requirement | Rationale | Verification and acceptance |
| --- | --- | --- | --- |
| SYS-REC-01 | Each run shall have a distinct internal run ID and record the entered or scanned cartridge device identifier and applicable production identifiers separately, together with the identity source and validation status. | Preserve traceability without assuming a lot identifies an individual cartridge. | Create runs using distinct controlled test identities; retrieve them and verify unique run IDs, exact identifier fields, source and validation status. Required identity fields and format: **TBD**. |
| SYS-REC-02 | A missing, malformed, wrong-product or expired required cartridge identifier shall prevent a normal result and identify the reason. | Prevent analysis with an unverified or unsuitable cartridge. | Test each condition with controlled identities; each is blocked or invalid, displays the relevant reason and has no normal output. Product and expiry rules: **TBD**. |
| SYS-REC-03 | Each saved run shall include reader and camera identifiers, timestamp and clock status, acquisition settings, calibration version, image reference, QC states and reasons, and software/model versions when applicable. | Make the result and its context auditable. | Compare a saved run to its controlled test inputs and active configuration; all applicable fields are present and match. Missing required context shall be flagged, not invented. |
| SYS-REC-04 | Authorized users shall be able to retrieve all retained runs associated with a specified cartridge lot and inspect their configurations and QC states. | Support investigation of a potentially affected lot. | Seed at least two lots with multiple controlled test records; query each lot and verify all and only its retained records are returned with the required details. |
| SYS-APP-01 | The mobile app shall show reader connection and readiness, start acquisition, and show progress, run identity, result state and QC reasons. | Provide a usable end-to-end operator workflow. | Perform a complete acquisition and a failed-QC scenario on each supported platform; inspect that all listed states and details are displayed and correspond to the reader record. Supported platforms: **TBD**. |
| SYS-APP-02 | The reader shall reject a duplicate acquisition request while a run is active and the app shall display that the reader is busy. | Avoid overlapping acquisitions and ambiguous records. | Send a second start request during an active run; it is rejected, the original run remains identifiable and the app indicates busy status. |
| SYS-APP-03 | Reader control and access to run data shall require an authenticated, authorized peer over a protected connection. | Reduce unauthorized control and data exposure. | Using the approved threat model and protocol, test paired authorized access and attempts by unpaired, revoked and unauthorized peers; authorized operations work and each unauthorized operation is rejected. Pairing and authorization policy: **TBD**. |
| SYS-APP-04 | The app shall not silently replace invalid, missing or stale data with a successful result when disconnected or after a timeout. | Avoid misleading offline behavior. | Disconnect or time out during an active run; confirm the app displays the connection or uncertainty state and does not claim success without a subsequently retrieved complete record. |

## Review and open actions

- [ ] Assign product, engineering, assay, safety and quality reviewers and record their approval or requested changes.
- [ ] Specify intended use, assay, user, environment, UDI obligations and applicable standards before making clinical or production claims.
- [ ] Approve numerical limits, datasets, representative devices, test methods and sample sizes for all TBD acceptance criteria.
- [ ] Link each approved requirement to its design, hazards/risk controls and executed verification evidence; resolve gaps before release.
- [ ] Review whether these requirements introduce hazards, including incorrect QC rejection, incorrect identity binding and misleading status information.
