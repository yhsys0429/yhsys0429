# 유현 · Vision AI & Embedded SW

카메라 영상을 분석하고, 그 결과로 기기가 언제 어떻게 반응할지 설계합니다.  
Jetson에서 얼굴 인식 결과를 안정화하고, ROS 2에서 객체의 3차원 위치를 계산하는 코드를 작성했습니다.

**주요 기술**　Python · OpenCV · YOLO · ROS 2 · Linux · MQTT  
**연락처**　[yhsys0429@gmail.com](mailto:yhsys0429@gmail.com)

## [Smart EQ](https://github.com/3ShotCoffee/Smart_EQ) · 사용자 맞춤형 오디오

**담당 — Jetson 얼굴 등록·식별 및 사용자 전환 로직**

같은 사람도 순간적으로 미등록 사용자(`Unknown`)로 인식되면 EQ가 불필요하게 바뀔 수 있었습니다. 이를 줄이기 위해 사용자 전환에 두 가지 기준을 적용했습니다.

- **새 사용자 확정**　InsightFace로 추출한 얼굴 특징을 등록된 얼굴 특징과 코사인 유사도로 비교합니다. 같은 ID가 **20프레임 연속** 나오면 사용자를 확정합니다.
- **기존 사용자 유지**　일시적으로 `Unknown`이 나와도 직전 확정 얼굴과 현재 얼굴의 검출 박스 간 **IoU가 0.5 이상**이면 기존 ID를 유지합니다.

확정한 ID와 얼굴 상태를 MQTT로 Raspberry Pi에 전달해 사용자별 EQ 프리셋과 연동했습니다.

[판정 로직](https://github.com/3ShotCoffee/Smart_EQ/blob/main/jetson/recognize_and_register_improved.py#L711-L800) · [사용자 등록 코드](https://github.com/3ShotCoffee/Smart_EQ/blob/main/jetson/recognize_and_register_improved.py#L194) · [동작 시연](https://github.com/3ShotCoffee/Smart_EQ#vision-기능)

## [Jetson 자율주행](https://github.com/LeeKiBeom1/jetson_car/tree/feature/jetson-vision/jetson) · 진행 중

**담당 — ROS 2 객체 인식 노드 및 YOLO 모델 평가**

- **위치 추정**　RealSense D435의 RGB 영상과 정렬된 깊이 영상을 동기화했습니다. 검출 박스 중심 5×5 영역의 유효 깊이 중앙값과 카메라 내부 파라미터로 객체의 3차원 위치를 계산했습니다.
- **실기 검증**　Jetson에서 깊이 샘플링 단위 테스트 4개를 통과했고, D435를 연결해 검출 결과와 주석 영상을 ROS 2 토픽으로 발행했습니다.
- **모델 비교**　WSL2 CPU에서 COCO128 이미지 128장으로 YOLO **8종**을 예비 평가했습니다. 전체 mAP50–95는 **YOLOv8s(58.95%)**, 사람 재현율은 **YOLO26s(75.59%)**가 가장 높았습니다. 주행용 모델은 실차 검증 후 선정할 예정입니다.

[인식 노드](https://github.com/LeeKiBeom1/jetson_car/blob/feature/jetson-vision/jetson/src/yolo_perception/yolo_perception/yolo_node.py) · [평가 코드](https://github.com/LeeKiBeom1/jetson_car/blob/feature/jetson-vision/jetson/tools/evaluate_detection.py) · [8종 비교 결과](https://github.com/LeeKiBeom1/jetson_car/blob/feature/jetson-vision/jetson/PROJECT_CONTEXT.md#8개-모델로-후보군-확대) · [병합된 PR](https://github.com/LeeKiBeom1/jetson_car/pull/7)

## [TOPST-AI](https://github.com/Samana0104/TOPST-AI) · 산업 안전 관제 · 진행 중

**담당 — 다중 카메라 관제, 추론 제어 및 화재 경보 연동**

- D3-G 관제 화면에서 카메라별로 작업자·화재 감지를 켜고 끌 수 있도록 구현했습니다. 설정을 MQTT로 전달해 AI-G가 비활성화된 모델의 추론을 건너뛰도록 했습니다.
- 화재 감지 중에는 Raspberry Pi 부저를 울리고, 감지가 해제되면 즉시 멈추도록 연동했습니다.
- 카메라가 늘면서 브라우저의 동시 연결 제한으로 상태 조회가 지연됐습니다. 카메라별 영상 연결을 **프레임 일괄 요청**으로 바꾸고 변경된 JPEG만 전송해 타임아웃을 해결했습니다.

[추론 제어와 테스트](https://github.com/Samana0104/TOPST-AI/commit/1afe8204461bcf490e311f59a245d7580e6da7ee) · [부저 제어](https://github.com/Samana0104/TOPST-AI/commit/07790848592548d30a7346df0f38ea00355ba9f1) · [타임아웃 개선](https://github.com/Samana0104/TOPST-AI/commit/03a9a6930d5d76891c17d08c276ba8b18e73ab50)

## 그 외 팀 프로젝트

| 프로젝트 | 담당 업무 |
| --- | --- |
| [손동작 미로 게임](https://github.com/gayoung228/Project-ExitMaze) | OpenCV 웹캠 영상 처리와 MediaPipe 손 랜드마크 검출 구현 |
| [STM32 엘리베이터](https://github.com/JuEuPy/kccistc-stm32-elevator) | STM32 보드 및 회로 구성, 모터·엔코더 핀 배치 문서화 |
