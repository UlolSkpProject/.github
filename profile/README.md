# 2026년 AI활용 공간정보구축사업

### SketchUp 모델에서 실내공간정보까지

ULOL은 실내공간 모델을 **분류하고, 색상을 입히고, 검수하고, 목적에 맞는 형식으로 내보내는** SketchUp 확장을 만듭니다. 이 저장소들은 2026년 AI 활용 공간정보 구축 업무에서 쓰는 SeoulSpace 도구 모음을 담고 있습니다.

**모델 제작** `Tag Helper → RM Helper` · **품질 확인** `SeoulSpace Verify` · **산출** `OBJ Exporter / IndoorGML Modeler`

---

## 모델은 이렇게 흘러갑니다

| 순서 | 프로젝트 | 하는 일 |
| --- | --- | --- |
| 01 · 분류 | [Tag Helper](https://github.com/UlolSkpProject/Tag_Helper) | 시설 유형·객체 분류·층을 선택해 TAG를 계산하고 Outliner 계층을 정리합니다. |
| 02 · 표현 | [RM Helper](https://github.com/UlolSkpProject/RM_helper) | RM 공간의 태그와 팔레트를 매칭해 표준 재질을 일괄 또는 직접 적용합니다. |
| 03 · 검수 | [SeoulSpace Verify](https://github.com/UlolSkpProject/SeoulSpace-Verify) | Modeling·RM·Bounding Box의 열린 입체, 재질, 태그, 간섭 등을 검사하고 문제 위치를 찾습니다. |
| 04 · 형상 출력 | [OBJ Exporter](https://github.com/UlolSkpProject/SeoulSpace-obj-Exporter) | Bounding Box, 층별 Modeling, 개별 RM 구역을 OBJ로 나누어 내보냅니다. |
| 05 · 공간정보 출력 | [IndoorGML Modeler](https://github.com/UlolSkpProject/IndoorGML_3DSpace_Modeler) | 닫힌 3D 공간을 `CellSpace`로 등록하고 `State`·`Transition` 연결을 편집·검증해 IndoorGML을 만듭니다. |

이 순서는 대표적인 작업 흐름입니다. OBJ와 IndoorGML은 서로 다른 산출물이므로 필요한 경로를 선택합니다. Verify는 SketchUp 모델의 품질을 살피고, IndoorGML Modeler는 생성한 공간·연결과 형상을 별도로 검증합니다.

### 화면 미리보기

다섯 확장 이미지는 완료보고회 발표자료 4·5·7쪽에 수록된 작업 당시 사례입니다. 현재 UI와 다를 수 있으며, 이미지를 누르면 원본 크기로 볼 수 있습니다. Manager 이미지는 현재 HTML 예시 화면이고 공개 배포 패키지로 연결됩니다.

| [Tag Helper](https://github.com/UlolSkpProject/Tag_Helper) | [RM Helper](https://github.com/UlolSkpProject/RM_helper) |
| --- | --- |
| [![Tag Helper에서 공공시설 에스컬레이터의 분류와 태그를 고른 발표 당시 작업 화면](assets/tag-slide-300w.png)](assets/tag-slide-full.png) | [![RM Helper의 공간별 재질 매칭 목록과 팔레트 작업 화면](assets/rm-slide-300w.png)](assets/rm-slide-full.png) |
| [SeoulSpace Verify](https://github.com/UlolSkpProject/SeoulSpace-Verify) | [OBJ Exporter](https://github.com/UlolSkpProject/SeoulSpace-obj-Exporter) |
| [![Verify로 확인할 수 있는 객체 간 간섭의 모델 사례](assets/verify-slide-300w.png)](assets/verify-slide-full.png) | [![OBJ Exporter의 파일 일괄 출력 진행 사례](assets/obj-slide-300w.png)](assets/obj-slide-full.png) |
| [IndoorGML Modeler](https://github.com/UlolSkpProject/IndoorGML_3DSpace_Modeler) | [Extension Manager](https://github.com/UlolSkpProject/ULOL-Extension-Repository/tree/main/rbz/ulol_extension_manager) |
| [![SketchUp에서 실내 공간과 이동 그래프를 편집하는 발표 당시 화면](assets/indoor-slide-300w.png)](assets/indoor-slide-full.png) | [![Extension Manager 확장 목록](assets/extension-manager.png)](https://github.com/UlolSkpProject/ULOL-Extension-Repository/tree/main/rbz/ulol_extension_manager) |

## 배포는 이렇게 이어집니다

```mermaid
flowchart LR
    A[확장 소스 저장소] --> B[공통 배포 워크플로]
    B --> C[Extension Repository]
    C --> D[manifest.json]
    C --> E[RBZ 패키지]
    D -->|온라인 목록| F[Extension Manager]
    E -->|온라인 다운로드| F
    E -->|오프라인 폴더에 복사| H[오프라인 폴더]
    H -->|패키지 정보 읽기| F
    F --> G[SketchUp 확장 설치·업데이트]
```

### Extension Repository · 배포 파일을 모으는 곳

[ULOL Extension Repository](https://github.com/UlolSkpProject/ULOL-Extension-Repository)는 확장의 배포 목록인 [`manifest.json`](https://github.com/UlolSkpProject/ULOL-Extension-Repository/blob/main/manifest.json), [RBZ 패키지](https://github.com/UlolSkpProject/ULOL-Extension-Repository/tree/main/rbz), [사용 설명서](https://github.com/UlolSkpProject/ULOL-Extension-Repository/tree/main/manual)를 관리합니다. 배포 워크플로가 실행되면 확장 소스에서 버전과 설명을 읽고 RBZ를 만든 뒤 목록을 갱신합니다. 네이티브 기능이 포함된 확장은 Ruby ABI와 Windows 플랫폼에 맞는 패키지를 별도로 게시할 수 있습니다.

### Extension Manager · SketchUp에서 배포 목록을 읽는 곳

**SeoulSpace Extension Manager**는 온라인에서 `manifest.json`을 읽어 설치·업데이트 가능한 확장을 보여 줍니다. 여러 빌드가 있으면 현재 SketchUp의 Ruby ABI와 플랫폼에 맞는 RBZ를 선택합니다. 오프라인에서는 지정한 폴더의 RBZ 내부 `seoul_space_package.json`을 읽어 패키지를 식별합니다. 설치 상태 확인, 자동 로드 설정, 관리 대상 확장 삭제도 담당합니다. [공개 배포 패키지](https://github.com/UlolSkpProject/ULOL-Extension-Repository/tree/main/rbz/ulol_extension_manager)는 Extension Repository에서 확인할 수 있습니다.

---

**모델을 만드는 도구와 배포를 관리하는 도구는 따로 발전시킵니다.** 각 프로젝트의 기능과 화면은 위 저장소에서, 배포되는 패키지와 목록은 Extension Repository에서 확인할 수 있습니다.

---

## 업무에서 달라진 점

공공시설의 실내 모델은 2D 도면과 현장 확인 내용을 3D 형상으로 옮긴 뒤에도 객체의 분류, 공간의 재질, 형상 오류와 출력 범위를 맞춰야 합니다.
반복되는 선택은 규칙과 미리보기로 옮기고, 눈으로 찾기 어려운 문제는 모델의 해당 위치에서 확인할 수 있도록 했습니다.
이를 통해 업무 효율 및 결과물 품질 향상의 효과가 있었습니다.

[![완료보고회 발표자료의 반복 작업과 오류 개선 사례 요약](assets/improvement-slide-640w.png)](assets/improvement-slide-full.png)

완료보고회 발표자료 3쪽의 문제·개선 요약입니다. 이미지를 누르면 원본 크기로 볼 수 있습니다.

| 반복되거나 어려웠던 일 | 도구로 바꾼 방식 | 작업에서 확인할 수 있는 변화 |
| --- | --- | --- |
| 분류 코드를 찾아 태그를 직접 입력하고 객체를 계층에 배치 | **Tag Helper**가 분류·층에 따른 태그와 모델 폴더 경로를 미리 보여 주고 적용 | 같은 기준으로 이름과 계층을 정리 |
| 공간마다 재질을 골라 칠하고 모델 면의 앞·뒷면 상태를 확인 | **RM Helper**가 공간 태그와 팔레트를 매칭하고 실제 모델 면에 재질을 적용 | 같은 용도의 공간에 같은 재질 기준을 적용 |
| 층·구역을 바꿔 가며 파일을 반복 출력 | **OBJ Exporter**에서 대상을 먼저 검토하고 층·구역별 출력 계획을 실행 | 출력 범위와 파일 단위를 저장 전에 확인 |
| 재질 누락, 열린 입체, 객체 간 간섭을 육안으로 탐색 | **SeoulSpace Verify**가 검사 항목을 실행하고 결과를 모델 위치와 연결 | 문제를 찾아 수정한 뒤 같은 기준으로 다시 점검 |
| 공간 생성·연결·검증을 다시 시작하거나 따로 처리 | **IndoorGML Modeler**가 실내 공간 객체와 이동 연결을 편집·저장하고 오류 확인·재검사를 지원 | 작업을 이어서 수정하고 공간 형상과 연결 관계를 함께 확인 |

검수와 수정은 한 번으로 끝나는 순서가 아니라 작업 중 반복하는 과정입니다. OBJ는 3D 형상·재질을 전달하고, IndoorGML은 공간과 그 사이의 연결을 기록하므로 목적에 따라 산출물을 선택합니다.

완료보고회 발표 사례에서는 가락시장 모델의 실내 공간 객체 생성이 **248.2초 → 58.5초**, GML 출력이 **1,946초 → 14.9초**로 기록됐습니다. 이는 발표 당시 특정 모델과 기존·개선 도구의 비교이며, 판정 방식도 달라 모든 모델이나 현재 버전의 처리 시간을 보장하지 않습니다.
