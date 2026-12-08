# ADF 파이프라인 README

SQL Server 데이터를 Azure Data Factory(ADF)를 통해 Azure Data Lake Storage(ADLS)에 Parquet 형식으로 적재하는 파이프라인이다.

## 1. PL_SQL_TO_ADLS_TEST_PARQUET

SQL Server의 지정된 테이블을 ADLS에 전체 적재하는 테스트용 파이프라인이다.

- `SqlServerTable1` Dataset에서 전체 데이터를 조회한다.
- 17개 컬럼을 명시적으로 매핑하고 Parquet 형식으로 변환한다.
- `Parquet1` Dataset에 지정된 위치에 저장한다.

**실행 흐름:** `Copy data1`

```mermaid
flowchart TD
    A[SQL Server: SqlServerTable1] --> B[Copy data1]
    B --> C[17개 컬럼 매핑 및 Parquet 변환]
    C --> D[ADLS: Parquet1]
```

## 2. PL_SQL_TO_ADLS_INCREMENTAL

`modified_at` 컬럼과 Watermark를 기준으로 신규 및 변경 데이터를 증분 적재하는 파이프라인이다.

- `p_schema_name`, `p_table_name` 파라미터로 적재 대상 테이블을 지정한다.
- `dbo.ADF_WATERMARK`에서 이전 기준값을 조회하고, 원본 테이블의 `MAX(modified_at)`을 현재 기준값으로 조회한다.
- 이전 기준값 초과, 현재 기준값 이하의 데이터만 복사한다. 현재 기준값이 이전 기준값보다 크지 않으면 복사를 수행하지 않는다.
- 복사 성공 시 `dbo.usp_adf_update_watermark` 프로시저를 호출하여 기준값을 갱신하고, 복사 실패 시 파이프라인을 실패 처리한다.
- 저장 경로: `erp/{table_name}/{yyyy/MM/dd}/{RunId}.parquet` (UTC 기준)

**실행 흐름:** `LK_GET_WATERMARK` → `LK_GET_CURRENT_WATERMARK` → `IF_HAS_DATA` → `COPY_SQL_TO_ADLS` → `SP_UPDATE_WATERMARK` (복사 실패 시 `FAIL_COPY`)

```mermaid
flowchart TD
    A[LK_GET_WATERMARK: 이전 기준값 조회] --> B[LK_GET_CURRENT_WATERMARK: 현재 기준값 조회]
    B --> C{IF_HAS_DATA: 현재 기준값이 더 큰가?}
    C -->|Yes| D[COPY_SQL_TO_ADLS: 증분 데이터 저장]
    C -->|No| E[정상 종료: 복사 생략]
    D -->|성공| F[SP_UPDATE_WATERMARK: 기준값 갱신]
    D -->|실패| G[FAIL_COPY: 실패 처리]
    F --> H[정상 종료]
```

## 3. pl_full_master

관리 테이블을 기반으로 여러 테이블의 전체 적재를 제어하는 Master 파이프라인이다.

- `adf_test.BatchTable`에서 `is_active = 1`인 테이블 목록을 조회한다.
- ForEach를 통해 최대 2개 테이블을 병렬로 처리한다.
- 각 테이블의 `table_id`, `schema_name`, `table_name`을 `pl_full_table`에 전달하고 실행 완료를 기다린다.

**실행 흐름:** `LK_Tables` → `FE_Tables` → `EP_Table` → `pl_full_table` 호출

```mermaid
flowchart TD
    A[LK_Tables: 활성 테이블 목록 조회] --> B[FE_Tables: 최대 2개 병렬 처리]
    B --> C[EP_Table: 테이블 정보 전달]
    C --> D[pl_full_table 호출]
    D --> E[Child 실행 완료 대기]
```

## 4. pl_full_table

Master 파이프라인에서 전달받은 개별 테이블을 ADLS에 전체 적재하는 Child 파이프라인이다.

- `schema_name`, `table_name`을 이용해 동적으로 `SELECT *` 쿼리를 생성한다.
- 원본 컬럼을 자동 매핑하여 Parquet 형식으로 저장한다.
- 한국 시간(KST)과 GUID를 조합하여 파일명을 생성한다.
- 저장 경로: `raw/{table_name}_{yyyyMMdd_HHmmss}_{GUID}.parquet`

**실행 흐름:** `CP_ToParquet`

```mermaid
flowchart TD
    A[테이블 정보 전달받음] --> B[CP_ToParquet: 동적 SELECT 쿼리 실행]
    B --> C[전체 데이터 자동 매핑 및 Parquet 변환]
    C --> D[ADLS raw 폴더에 저장]
```

## 파이프라인 요약

| 파이프라인                    | 역할                                    | 적재 방식      |
|-------------------------------|-----------------------------------------|----------------|
| `PL_SQL_TO_ADLS_TEST_PARQUET` | 단일 테이블 복사 및 Parquet 변환 테스트 | 전체 적재      |
| `PL_SQL_TO_ADLS_INCREMENTAL`  | Watermark 기반 변경 데이터 수집         | 증분 적재      |
| `pl_full_master`              | 다중 테이블 적재 대상 조회 및 실행 제어 | 전체 적재 제어 |
| `pl_full_table`               | 개별 테이블 데이터 복사 및 저장         | 전체 적재      |

`pl_full_master`와 `pl_full_table`은 Master-Child 구조로 연결되어 있으며, 나머지 두 파이프라인은 별도로 실행되는 구조이다.
