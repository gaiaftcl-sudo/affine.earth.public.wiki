# ISPE GAMP 5 Bidirectional Requirements Traceability Matrix (`RTM`)

> **Executable Digest Lock (`Gate -32973`):**
> - `RELEASE_COMMIT_SHA40`: `a9f43ad7088a4e5ca454fe2f52d2abea5be9ce1a`
> - `CORE_WASM_SHA256`: `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472` (`168,987 B`)
> - `CLINICAL_WASM_SHA256`: `e80b7cf6d4d9a95daf0cbaad5580ba3c70682bc9f7666ee75a6b9b81e1a41f7f` (`2725 B`)
> - `AFFY_CLI_SHA256`: `359d118c4a23da290aa2ac40b597612d99dfa13069975f4ed1c8118215374e07`
> - `WEBDAVD_SHA256`: `c771acc7b8a837290f79e9ab38634cc0f384e6cb9777bc58c5de524c877fe3c5`

| URS ID | FS ID | DS Court & Enforced Trap | 1:1 `affy` CLI Command (`-32906`) | OQ Test (`10,000 bps`) | PQ Real-PNG Evidence (`Gate -32656`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `URS-11-01` | `FS-VAL-01` | `M8GAMP5TraceabilityAndReleaseLockCourt` (`-32973`) | `affy gamp5 verify --strict-lockstep` | `M8ClinicalTrialAndGAMP5LockstepTests.testGAMP5TraceabilityAndReleaseLockCourt` (`100.00%` `llvm-cov`) | `clin-08-gamp5-rtm-binder.png` (`57959b25a6402cba…`) |
| `URS-11-02` | `FS-EDC-01` | `M8ClinicalTrialWasmEDCRTSMAndSafetyCourt` (`-32967`) | `affy clinical edc update --study DEMO-ONC-PHASE1-001 --reason "PI verified lab correction"` | `M8ClinicalTrialAndGAMP5LockstepTests.testClinicalTrialWasmEDCRTSMAndSafetyCourt` (`100.00%` `llvm-cov`) | `clin-02-edc-fhir-cow-audit.png` (`20c54af7161d6e3e…`) |
| `URS-11-03` | `FS-SIG-01` | `M8FDAClinicalPart11AndECTDCourt` (`-32878`) | `affy clinical edc pi-sign-11-50 --study DEMO-ONC-PHASE1-001 --meaning Approval` | `M8FDAClinicalPart11AndBatchINDTests.testPart11AuditAndECTDPackage` (`100.00%` `llvm-cov`) | `clin-02-edc-fhir-cow-audit.png` (`20c54af7161d6e3e…`) |
| `URS-11-04` | `FS-ACL-01` | `M8SovereignFinalCutoverAndLensCourt` (`-32952`) | `affy vault view-as regulator` | `M8ValidationGame25LangWebDAVAndAddendumTests.testSovereignFinalCutoverAndLensCourt` (`100.00%` `llvm-cov`) | `clin-06-rbqm-dia-etmf.png` (`6d9f59c23ec2604d…`) |
| `URS-312-01` | `FS-DOSE-01` | `M8ClinicalTrialWasmEDCRTSMAndSafetyCourt` (`-32968`) | `affy clinical rtsm evaluate-boin-dose --study DEMO-ONC-PHASE1-001 --cohort 1 --evaluable 3 --dlt 0` | `M8ClinicalTrialAndGAMP5LockstepTests.testClinicalTrialWasmEDCRTSMAndSafetyCourt` (`100.00%` `llvm-cov`) | `clin-03-rtsm-boin-dose.png` (`0bb5f042c6092ae6…`) |
| `URS-312-02` | `FS-PV-01` | `M8ClinicalTrialWasmEDCRTSMAndSafetyCourt` (`-32970`) | `affy clinical safety export-e2br3-and-3500a --study DEMO-ONC-PHASE1-001` | `M8ClinicalTrialAndGAMP5LockstepTests.testClinicalTrialWasmEDCRTSMAndSafetyCourt` (`100.00%` `llvm-cov`) | `clin-05-safety-e2br3-clock.png` (`67237d6ce01f14a0…`) |
| `URS-E6R3-01` | `FS-EPRO-RTSM-01` | `M8ClinicalTrialWasmEDCRTSMAndSafetyCourt` (`-32969`) | `affy clinical epro render-econsent --study DEMO-ONC-PHASE1-001 --lang es` | `M8ClinicalTrialAndGAMP5LockstepTests.testClinicalTrialWasmEDCRTSMAndSafetyCourt` (`100.00%` `llvm-cov`) | `clin-04-econsent-25lang-epro.png` (`d714deab1d022eaf…`) |
| `URS-E6R3-02` | `FS-RBQM-01` | `M8ClinicalTrialWasmEDCRTSMAndSafetyCourt` (`-32971`) | `affy clinical design branch-amendment --study DEMO-ONC-PHASE1-001 --version 2` | `M8ClinicalTrialAndGAMP5LockstepTests.testClinicalTrialWasmEDCRTSMAndSafetyCourt` (`100.00%` `llvm-cov`) | `clin-01-protocol-designer.png` (`ddcd75c43ce8d939…`) |
| `URS-FHIR-01` | `FS-FHIR-01` | `M8SovereignEcosystemAddendumCourt` (`-32946`) | `affy clinical edc enter --study DEMO-ONC-PHASE1-001 --fhir-local-zdr` | `M8ValidationGame25LangWebDAVAndAddendumTests.testSovereignEcosystemAddendumCourt` (`100.00%` `llvm-cov`) | `clin-02-edc-fhir-cow-audit.png` (`20c54af7161d6e3e…`) |
| `URS-CDISC-01` | `FS-SUBM-01` | `M8ClinicalTrialWasmEDCRTSMAndSafetyCourt` (`-32971`) | `affy clinical publish compile-ectd-v322-v40 --study DEMO-ONC-PHASE1-001` | `M8ClinicalTrialAndGAMP5LockstepTests.testClinicalTrialWasmEDCRTSMAndSafetyCourt` (`100.00%` `llvm-cov`) | `clin-07-cdisc-ectdv4-publisher.png` (`88130df9e4e5b206…`) |
| `URS-ISO13485-01` | `FS-CSA-01` | `M8DiscoveryValidationLanguageGameCourt` (`-32939`) | `affy game export-csa DEMO-ONC-PHASE1-001` | `M8ValidationGame25LangWebDAVAndAddendumTests.testDiscoveryValidationLanguageGameCourt` (`100.00%` `llvm-cov`) | `clin-07-cdisc-ectdv4-publisher.png` (`88130df9e4e5b206…`) |
| `URS-GAMP-01` | `FS-SYNC-01` | `M8GAMP5TraceabilityAndReleaseLockCourt` (`-32973`) | `affy gamp5 release-sync --verify-lockstep` | `M8ClinicalTrialAndGAMP5LockstepTests.testGAMP5TraceabilityAndReleaseLockCourt` (`100.00%` `llvm-cov`) | `clin-08-gamp5-rtm-binder.png` (`57959b25a6402cba…`) |
