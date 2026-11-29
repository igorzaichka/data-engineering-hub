# Naming Conventions

**Connections**: `(PROJECT_NAME/DOMAIN)_[CONNECTIONTYPE]_[LOGICAL_NAME]_[FLAG(S)]`
**Project**: `[DOMAIN]_[PROJECT_NAME]`
**Folders**: `[SOURCE_SYSTEM]_[TARGET_SYSTEM]_(IDENTIFIER)`
**Mappings**: `M_[SOURCE]_[TARGET]_[NAME]_(LOADING_STRATEGY)`
**Mapping Transformations**:

- **Source**: `SRC_[OBJECTNAME]`
- **Target**: `TGT_[OBJECTNAME]`
- **Aggregator**: `AGG_[BRIEFDESCRIPTION]`
- **Cleanse**: `CLN_[BRIEFDESCRIPTION]`
- **Data Masking**: `DMSK_[BRIEFDESCRIPTION]`
- **Deduplicate**: `DEDUP_[BRIEFDESCRIPTION]`
- **Expression**: `EXP_[BRIEFDESCRIPTION]`
- **Filter**: `FIL_[BRIEFDESCRIPTION]`
- **Hierarchy Builder**: `HRBLD_[BRIEFDESCRIPTION]`
- **Hierarchy Parser**: `HPAR_[BRIEFDESCRIPTION]`
- **Java**: `JVA_[BRIEFDESCRIPTION]`
- **Joiner**: `JNR_[SOURCETABLE/FILENAME1_SOURCETABLE/FILENAME2]`
- **Lookup**: `LKP_[LOOKUPTABLENAME]`
- **Mapplet**: `MPLT_[BRIEFDESCRIPTION]`
- **Normalizer**: `NRM_[SOURCENAME]`
- **Parse**: `PAR_[SOURCENAME]`
- **Rank**: `RNK_[BRIEFDESCRIPTION]`
- **Router**: `RTR_[BRIEFDESCRIPTION]`
- **Rule Specification**: `RSPEC_[BRIEFDESCRIPTION]`
- **Sequence Generator**: `SEQ_[BRIEFDESCRIPTION]`
- **Sorter**: `SRT_[BRIEFDESCRIPTION]`
- **SQL**: `SQL_[PROCEDURENAME_OR_STATEMENTNAME]`
- **Structure Parser**: `SPAR_[BRIEFDESCRIPTION]`
- **Transaction Control**: `TC_[BRIEFDESCRIPTION]`
- **Union**: `UN_[BRIEFDESCRIPTION]`
- **Verifier**: `VRF_[BRIEFDESCRIPTION]`
- **Web Services**: `WS_[BRIEFDESCRIPTION]`

**Mapping task**: `MT_[SOURCE]_[TARGET]_[NAME]_(LOADING_STRATEGY)`
**Taskflow**: `TF_[LOGICAL_NAME]_(LOADING_STRATEGY)`

**Taskflow/Mapping parameters**:

- **Input Parameters/fields**: `IN_[LOGICAL_NAME]`
- **In-out Parameters**: `IO_[LOGICAL_NAME]`
- **Output Fields**: `OUT_[LOGICAL_NAME]`
- **Temporary Fields**: `TMP_[LOGICAL_NAME]`

**Taskflow components**:

- **Data Task**: `DT_[TASKNAME]`
- **Assignment**: `ASN_[ASSIGNMENT_FUNCTION]`
- **Ingestion Task**: `IT_[INGESTION_TASK_NAME]`
- **Decision**: `DCN_[DECISION_NAME]`
- **Throw Error**: `ERR_[TASK_RELATED]`
- **Subtaskflow**: `STF_[TASKFLOW_NAME]`
- **Notification**: `NTF_[NOTIFICATION_NAME]`
- **Command**: `CMD_[COMMAND_NAME]`
