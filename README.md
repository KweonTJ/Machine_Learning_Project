# AI Vehicle Health Report System

## 1. Project Overview

- 차량 주행 데이터와 차량 상태 데이터를 활용하여 운전 습관을 분류하고, 이상 가능성을 추정하는 머신러닝 프로젝트입니다.
- 스마트폰 센서 및 OBD-II/CAN 주행 데이터와 공개 예지정비 벤치마크를 활용하여 모델의 성능을 평가하였습니다.
- 주행 이벤트와 차량 상태를 기반으로 점검 권장 항목 및 한국어 일일 차량 점검 리포트를 생성하는 데모 파이프라인을 구현하였습니다.

## 2. Key Features

### Data Processing & Machine Learning

- **Feature Engineering**: 가속도, 각속도, 속도, RPM, 엔진 부하, 냉각수 온도, 배터리 전압 등 데이터셋별 특성 추출 및 전처리
- **Driving Behavior Classification**: 표준화된 k-NN 및 Class Centroid 기반 운전 습관 분류
- **Driving Condition Classification**: OBD-II 주행 로그를 trip 단위로 집계하여 도로 조건 분류
- **Anomaly Detection**: Robust Z-score 기반 차량 텔레메트리 이상 탐지 및 예지정비 분류 실험
- **Health Report**: 주행 이벤트, 이상 점수, 규칙 기반 위험 점수 및 점검 권장 항목을 Markdown 리포트로 생성
- **Evaluation**: Accuracy, Precision, Recall, F1-score, Confusion Matrix 및 특성 중요도 지표 시각화

### Experimental Results

| Dataset | Task | Model | Samples | Accuracy | Macro F1 |
| --- | --- | --- | ---: | ---: | ---: |
| [Mendeley Phone Sensor](outputs/mendeley_metrics.json) | 운전 습관 분류 | k-NN (k=15) | 14,249 | 82.59% | 0.818 |
| [OBD-II/CAN](outputs/obd_can_metrics.json) | 운전 습관 분류 | Class Centroid | 555,000 | 97.63% | 0.965 |
| [KIT Automotive OBD-II](outputs/automotive_obd_ii_metrics.json) | 주행 조건 분류 | Class Centroid | 81 trips | 52.63% | 0.420 |
| [Vehicle Maintenance Telemetry](outputs/vehicle_maintenance_metrics.json) | 이상 탐지 | Robust Z-score | 1,970 | 97.76% | 0.791 |
| [AI4I 2020](outputs/ai4i_metrics.json) | 고장 여부 분류 | Class Centroid | 10,000 | 72.63% | 0.496 |

- 공개 데이터셋별로 약 75:25 학습/테스트 분할을 적용하였습니다. 각 실험의 입력 특성과 분류 목표가 다르므로 성능 수치는 동일 과제에 대한 모델 간 직접 비교 결과가 아닙니다.
- OBD-II/CAN의 주행 스타일 라벨은 원본 라벨별 속도, RPM, 엔진 부하 등의 특성에 따라 매핑하였으며, 행 단위 분할이므로 미관측 운전자에 대한 일반화 성능은 별도 검증이 필요합니다.
- Vehicle Maintenance Telemetry와 AI4I는 외부에서 제공한 공개 합성/예지정비 벤치마크입니다. Vehicle Maintenance의 테스트 이상 샘플은 8개이며, AI4I의 고장 클래스 Precision은 0.087로 클래스 불균형에 대한 개선이 필요합니다.
- 내부 생성 합성 데이터 기반 [데모](outputs/metrics.json)의 운전 습관 분류 정확도는 97.50%, Macro F1은 0.964입니다. 해당 수치는 위 공개 데이터 실험과 별도로 관리합니다.

### Result Visualization

| Mendeley Phone Sensor | OBD-II/CAN |
| :---: | :---: |
| ![Mendeley confusion matrix](outputs/figures/mendeley/mendeley_confusion_matrix.png) | ![OBD-II/CAN confusion matrix](outputs/figures/obd_can/obd_can_confusion_matrix.png) |

- [전체 실험 그래프 및 시각화 자료](outputs/figures/)
- [일일 차량 점검 리포트 예시](reports/demo_daily_report.md)

## 3. Source Code

| File / Directory | Description |
| --- | --- |
| [features.py](src/vehicle_health_report/features.py) | 주행 특성 추출 및 이벤트 계산 |
| [models.py](src/vehicle_health_report/models.py) | Centroid, k-NN, Robust Z-score 모델 |
| [mendeley.py](src/vehicle_health_report/mendeley.py) | 스마트폰 센서 전처리 및 분류 실험 |
| [expanded_experiments.py](src/vehicle_health_report/expanded_experiments.py) | OBD-II/CAN, KIT OBD-II, Vehicle Maintenance, AI4I 실험 |
| [pipeline.py](src/vehicle_health_report/pipeline.py) | 내부 합성 데이터 기반 통합 데모 |
| [recommendations.py](src/vehicle_health_report/recommendations.py) | 위험 점수 및 규칙 기반 점검 권장 로직 |
| [reporting.py](src/vehicle_health_report/reporting.py) | 한국어 Markdown 리포트 생성 |
| [evaluation.py](src/vehicle_health_report/evaluation.py) / [visualization.py](src/vehicle_health_report/visualization.py) | 모델 성능 평가 및 시각화 |
| [scripts/](scripts/) | 실험 및 문서 생성 스크립트 |
| [tests/](tests/) | 단위 테스트 |
| [outputs/](outputs/) / [reports/](reports/) | 실험 결과 및 보고서 |

### Environment & Execution

- **Language**: Python 3.10+
- **Libraries**: NumPy, pandas, Matplotlib, pytest

```bash
git clone https://github.com/KweonTJ/Machine_Learning_Project.git
cd Machine_Learning_Project
python3 -m pip install -r requirements.txt matplotlib

# 내부 생성 합성 데이터 기반 전체 데모
python3 scripts/run_demo.py --samples 800 --seed 42

# 공개 데이터셋 실험 (원본 데이터 준비 후 실행)
python3 scripts/run_mendeley_experiment.py
python3 scripts/run_additional_experiments.py

# 테스트
python3 -m pytest
```

원본 데이터는 저장소에 포함되어 있지 않으므로 [데이터셋 출처](docs/dataset_sources.md) 및 [데이터 준비 안내](docs/synthetic_data_audit.md)를 참고하여 다음 경로에 배치합니다.

| Dataset | Required Path |
| --- | --- |
| Mendeley | `data/raw/mendeley_phone_sensor/3_FinalDatasetCsv.csv` |
| OBD-II/CAN | `data/raw/obd_can/archive.zip` |
| KIT Automotive OBD-II | `data/raw/automotive_obd_ii/dataset/OBD-II-Dataset/` |
| Vehicle Maintenance | `data/raw/vehicle_maintenance/archive.zip` 또는 `data/raw/vehicle_maintenance/archive/synthetic_telemetry_data.csv` |
| AI4I | `data/raw/ai4i/ai4i2020.csv` |

추가 실험 스크립트는 지정 경로에 준비된 데이터셋을 대상으로 실행됩니다.

## 4. Development Notes

- [프로젝트 계획서](Machine%20Learning%20Project.pdf)
- [데이터베이스 조사 자료](Project%20Data%20Base.pdf)
- [구현 계획](docs/project_plan.md)
- [공개 데이터셋 출처](docs/dataset_sources.md)
- [공개 벤치마크 및 내부 생성 데이터 구분](docs/synthetic_data_audit.md)
- [최종 프로젝트 보고서 (PDF)](reports/final_project_report.pdf)
- [최종 발표 자료 (PPTX)](reports/final_project_presentation.pptx)

본 프로젝트는 공개 데이터셋별 baseline 모델의 성능과 점검 리포트 생성 구조를 검증한 학습용 프로토타입입니다. 실제 차량의 고장 진단 및 점검 권장 기능에 대한 통합 실차 검증은 수행하지 않았습니다.
