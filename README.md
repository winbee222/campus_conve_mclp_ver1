# 서울과학기술대학교 캠퍼스 편의점 입지 분석
**Convenience store locations at Seoul National University of Science and Technology (SeoulTech)**

## 프로젝트 소개 · Overview

**한국어**　서울과기대에서 편의점 4곳을 어디에 배치하면 쉬는 시간에 걸어서 이용할 수 있는 건물이 가장 많을까? 이 프로젝트는 교내 수요 건물 28곳을 대상으로 현재 편의점 배치와 최적 배치를 비교한다. 각 건물의 가중치는 1이며, 여러 점포를 이용할 수 있는 건물도 한 번만 센다. 현재 교내 점포는 서울테크노파크, 학생회관, 성림학사, 제2학생회관에 있다.

**English**　Where should four campus convenience stores be located so that the largest number of buildings are within walking distance during a class break? This project compares the current layout with optimal four-store layouts for 28 demand buildings at SeoulTech. Each building has equal weight and counts once, even if several stores are within reach. Building names are kept in Korean to match the campus map.

## 거리와 최적화 · Distance and optimization

| 항목 / Item | 한국어 | English |
|---|---|---|
| 보행거리 / Walking distance | QGIS에서 작성한 양방향 보행망을 따라 수요 건물 중심점에서 점포 중심점까지의 최단거리를 구한다. 보행망에 그린 건물 내부 연결선도 포함한다. | The shortest path runs from the demand building centroid to the store centroid along the mapped, bidirectional walking network, including mapped links inside buildings. |
| 편도 한도 / One-way budget | 10분 쉬는 시간에 구매 시간 2분을 가정하면 왕복 보행에 8분, 편도에 4분을 쓸 수 있다. 기본 한도는 **260m**이며 **65m/min = 3.9km/h**에 해당한다. | A 10-minute break with 2 minutes for shopping leaves 4 minutes of walking each way. The default one-way budget is **260 m**, equivalent to **65 m/min or 3.9 km/h**. |
| 직선거리와 우회계수 / Straight-line distance and detour factor | 같은 두 중심점의 유클리드 거리(EPSG:5179)를 구한다. 우회계수 **k = 보행거리 ÷ 직선거리**이며, 직선거리 모형의 커버 기준은 **보행 한도 ÷ k**다. 기본 가정인 k = 1.3에서는 260 ÷ 1.3 = **200m**다. | Euclidean distance is measured between the same centroids in EPSG:5179. The detour factor **k** is walking distance divided by straight-line distance. The straight-line coverage radius is the walking budget divided by k, giving **200 m** at k = 1.3. |
| 표본 우회계수 / Empirical estimates | 수요 건물에서 교내 후보 10곳까지 직선거리가 150~250m인 출발–도착 쌍 46개에서 평균 **1.3961**, 중앙값 **1.3814**을 얻었다. | Across 46 origin–destination pairs ending at the ten campus candidates with direct distances of 150–250 m, the mean factor was **1.3961** and the median was **1.3814**. |
| 입지 최적화 / Location optimization | 파이썬 노트북에서 Google OR-Tools의 CP-SAT로 최대 커버 입지 문제(MCLP)를 푼다. 최적값을 고정해 공동 최적 조합을 모두 찾고, 조합별 미커버 건물까지 전수조사로 검산한다. | The Python notebook solves the Maximal Covering Location Problem (MCLP) with Google OR-Tools CP-SAT. It fixes the proven optimum, enumerates all tied four-store layouts, and checks each layout and its uncovered buildings by exhaustive enumeration. |

## 시나리오와 결과 · Scenarios and results

기본 보행 한도 **260m**에서의 결과다. 행은 수요 건물 28곳, 열은 점포 위치다. 모든 시나리오에서 교내 점포 4곳을 선택한다. 교외 포함 시에는 **CU 과기대정문, 세븐일레븐, GS25 협동문, CU 대진하계** 네 곳을 모두 고정 운영한다.

Results use a **260 m walking-network budget**. Rows represent the 28 demand buildings and columns represent store locations. Every scenario selects four campus stores. Both scenarios with off-campus service include all four fixed stores in addition to the four selected campus locations.

| 행렬 / Matrix | 교내 후보 / Campus candidates | 고정 교외 점포 / Fixed outside stores | 현재 커버 / Current | 최적 커버 / Optimal | 공동 최적 조합 / Tied layouts |
|---|---:|---:|---:|---:|---:|
| 28×10 | 10 | 0 | 21/28 | 24/28 | 2 |
| 28×14 | 10 | 4 | 21/28 | 24/28 | 7 |
| 28×28 | 28 | 0 | 21/28 | 26/28 | 16 |
| 28×32 | 28 | 4 | 21/28 | 26/28 | 24 |

260m 보행 기준에서 **GS25 협동문**은 KB학사·불암학사·성림학사를, **CU 대진하계**는 KB학사·불암학사를 커버한다. 교외 네 곳을 포함하면 교내 후보 28곳의 최대 커버 수는 26개로 같고, 그 최적값을 달성하는 교내 배치는 16가지에서 24가지로 늘어난다. 예를 들어 28×32에서 **청운관·하이테크관·어의관·제2학생회관**을 선택하면 **혜성관·미래관**이 미커버다. 제2학생회관을 **상상관**으로 바꾸면 **대륙관·미래관**이 미커버가 된다.

Within 260 m on the walking network, GS25 협동문 covers KB학사, 불암학사 and 성림학사. CU 대진하계 covers KB학사 and 불암학사. With all 28 campus candidates, the four fixed stores increase the number of optimal campus layouts from 16 to 24. Both scenarios cover up to 26 buildings. For example, in 28×32, choosing **청운관, 하이테크관, 어의관, and 제2학생회관** leaves **혜성관 and 미래관** uncovered. Replacing 제2학생회관 with **상상관** leaves **대륙관 and 미래관** uncovered.

수림학사와 CU 대진하계의 중심점 간 직선거리는 195.94m이고, 최신 보행망의 최단거리는 267.14m다. 직선 200m 기준으로는 커버되며, 보행 260m 기준에서는 7.14m 초과한다.

The centroids of 수림학사 and CU 대진하계 are 195.94 m apart. Their shortest mapped walk is 267.14 m, which exceeds the 260 m walking budget by 7.14 m even though the store is within the 200 m straight-line radius.

## 파일 안내 · Repository files

| 파일 / File | 용도 / Purpose |
|---|---|
| [중심점_통합분석_MCLP.ipynb](./중심점_통합분석_MCLP.ipynb) | 거리·우회계수·커버리지·최적 배치를 계산한다. **6.1절**에서 조합별 미커버 건물을 확인할 수 있다. / Main analysis notebook. Section **6.1** lists every optimal layout and its uncovered buildings. |
| [중심점_분석_모음.xlsx](./중심점_분석_모음.xlsx) | 좌표, 거리·커버리지 행렬, 우회계수, 시나리오 결과를 담은 30개 시트. / A 30-sheet workbook with coordinates, distance and coverage matrices, detour factors, and results. |
| [docs/index.html](./docs/index.html) | 시나리오·배치·보행 한도를 바꾸며 커버 건물과 최단 경로를 볼 수 있는 웹 지도. / Interactive map for exploring coverage and walking routes. |
| [campus.gpkg](./campus.gpkg) | 노트북의 공간 데이터. 주요 레이어는 `walkway`, `building_centroid`, `outside_centroid`다. / Notebook input containing the walking network and the campus and off-campus centroids. |
| [teampro_폴더용.qgz](./teampro_폴더용.qgz) | 같은 폴더의 `campus.gpkg`를 참조하는 QGIS 프로젝트. / QGIS project with relative paths to the GeoPackage. |
| [team.xlsx](./team.xlsx) · [teampro.qgz](./teampro.qgz) · [teampro 중요.qgz](./teampro%20중요.qgz) | 프로젝트 참고용 엑셀 및 QGIS 파일. / Supporting spreadsheet and QGIS project files. |

## 사용 방법 · How to use

GitHub에서 **Code → Download ZIP**을 선택하고 압축을 푼다. / On GitHub, select **Code → Download ZIP** and extract the archive.

| 하고 싶은 일 / Goal | 한국어 | English |
|---|---|---|
| 지도 보기 / Explore the map | 압축을 푼 폴더에서 `docs/index.html`을 브라우저로 연다. 시나리오와 **최적 교내 4곳**을 고른 뒤 공동 최적 조합을 바꿔 본다. 출발 건물과 점포를 선택하면 최단 보행 경로가 나타난다. | Open the extracted `docs/index.html` in a browser. Select a scenario and **Optimal four stores**, then switch between tied layouts. Select an origin building and a store to see their shortest walking route. |
| 거리 바꾸기 / Change the budget | 지도에 편도 보행 한도를 입력하면 4분 기준 속도(m/min, km/h), 커버 건물, 최적 조합이 갱신된다. 직선거리 모형에서는 우회계수도 바꿀 수 있다. | Enter a one-way distance to update the implied four-minute speed in both units, coverage, and optimal layouts. In straight-line mode, the detour factor is also adjustable. |
| 엑셀 보기 / Read the workbook | `시나리오_결과`에서 현재·최적 배치를 비교하고 `공동_최적배치`에서 조합별 미커버 건물을 확인한다. 설정을 바꾸면 커버리지 수식이 갱신된다. 새 기준의 최적 조합은 노트북에서 다시 계산한다. | Compare current and optimal coverage in `시나리오_결과`. See `공동_최적배치` for each layout and its uncovered buildings. Coverage formulas respond to edited settings. Rerun the notebook to optimize under a new budget. |
| 분석 재실행 / Reproduce the analysis | **Windows에서 QGIS Desktop과 Jupyter**를 준비한다. 저장소 폴더에서 Jupyter를 시작하고 통합 노트북을 열어 **Run All**을 실행한다. 편도 한도는 1절의 `limit_m`에서 바꾼다. | On **Windows with QGIS Desktop and Jupyter**, start Jupyter in the repository folder, open the main notebook, and choose **Run All**. To change the budget, edit `limit_m` in Section 1. |

### 처음 실행할 때 · First-run setup

| 구분 / When | 한국어 | English |
|---|---|---|
| 실행 전 준비 / Before running | Windows에 **QGIS Desktop**과 **Python 3 커널을 사용할 수 있는 JupyterLab 또는 Jupyter Notebook**을 준비한다. 보행 경로 계산은 QGIS에 포함된 PyQGIS 기능을 사용하며, 별도 QGIS·Jupyter 플러그인 설치는 필요 없다. | On Windows, install **QGIS Desktop** and **JupyterLab or Jupyter Notebook with a Python 3 kernel**. Routing uses PyQGIS supplied with QGIS Desktop. No additional QGIS or Jupyter plugin is required. |
| 첫 실행 / First run | 저장소 폴더에서 노트북을 열고 **Run All**을 누른다. 1절에서 `pandas`와 `ortools`를 확인하고, 없으면 pip로 자동 설치한다. 거리 계산에는 `numpy`도 사용하며 보통 pandas와 함께 설치된다. 처음 패키지를 내려받을 때는 인터넷 연결이 필요하다. | Open the notebook from the repository folder and choose **Run All**. Section 1 uses pip to install `pandas` and `ortools` if missing. The notebook also imports `numpy`, normally installed with pandas. Downloading missing packages requires internet access. |
| 엑셀 재생성 / Excel export only | 마지막 셀에서 새 `.xlsx`까지 만들려면 **Node.js**와 **`@oai/artifact-tool`**이 필요하다. 이 도구가 없어도 최적화와 CSV 저장은 완료된다. 기존 엑셀과 웹 지도는 바로 열어 볼 수 있다. | The final cell requires **Node.js** and **`@oai/artifact-tool`** to generate a new `.xlsx`. Optimization and CSV export work independently. The included workbook and web map are ready to open. |

노트북과 `campus.gpkg`는 같은 폴더에 둔다. QGIS를 자동으로 찾지 못하면 Windows 환경 변수 `QGIS_PYTHON_BAT`에 QGIS 설치 폴더의 `bin/python-qgis.bat` 전체 경로를 지정하고 Jupyter를 다시 시작한다. 실행 결과는 `outputs/centers_only_…/`에 저장된다.

Keep the notebook and `campus.gpkg` in the same folder. If QGIS is not detected, set the Windows environment variable `QGIS_PYTHON_BAT` to the full path of `bin/python-qgis.bat` in your QGIS installation and restart Jupyter. Results are saved under `outputs/centers_only_…/`.
