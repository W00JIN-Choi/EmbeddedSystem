# 조도센서·CoAP 기반 스마트 커튼 개폐 장치

> Raspberry Pi와 I2C 조도센서(GY-30), SG90 서보모터, I2C LCD를 연결하고 **CoAP 프로토콜(GET/PUT/Observe)**로 자동·원격 제어하는 임베디드 IoT 개인 프로젝트입니다.

---

## 1. 프로젝트 개요

- **문제 배경**: 기존 상용 전동 커튼은 설치 비용이 높고 리모컨·앱 수동 조작에 의존하는 한계가 있습니다.
- **해결 방향**: 주변 밝기를 1초 주기로 자동 감지해 서보모터 각도를 제어하고, LCD 디스플레이와 Java Swing GUI 클라이언트로 실시간 상태를 확인·제어하는 저비용 스마트 커튼 프로토타입을 구현했습니다.

---

## 2. 하드웨어 구성 (Raspberry Pi)

| 부품 | 연결 핀 / 통신 방식 | 역할 |
| :--- | :--- | :--- |
| **조도센서 (GY-30)** | 3.3V · I2C SDA(3번) · SCL(5번) · 주소 `0x23` | 주변 밝기(lux) 실시간 측정 |
| **LCD 16×2 (I2C)** | 5V · I2C SDA(3번) · SCL(5번) *(버스 공유)* | 현재 모드(AUTO/MANUAL) 및 개폐 상태 2줄 출력 |
| **서보모터 (SG90)** | 5V · 8번 핀 SoftPWM | 0°(`0.5ms` 닫힘) / 90°(`1.5ms` 열림) 각도 제어 |

---

## 3. 소프트웨어 및 CoAP 통신 구조

- **CoAP 서버 (`Smart_Curtain_Server.java`)**: 조도센서(`/light`), 서보모터(`/servo`), LCD(`/lcd`) 리소스 등록 및 1초 주기 자동 제어 루프 수행
- **실시간 모니터링 (`Observe`)**: `GUI_client.java`에서 CoAP `GET + Observe` 요청으로 조도 변화를 실시간 수신
- **원격 제어 (`PUT`)**: Java Swing GUI에서 `AUTO / MANUAL` 모드 전환 및 수동 `OPEN / CLOSE` 명령 전송

---

## 4. 시연 영상 (Demo Video)

> GitHub 웹 편집창(Edit `README.md`)에서 10MB 이하 `.mp4` 시연 영상을 아래에 드래그 앤 드롭하면 바로 재생됩니다.

*(여기에 스마트 커튼 동작 `.mp4` 드래그 앤 드롭)*

---

## 5. 폴더 구조

```text
.
├── docs/
│   ├── Smart_Curtain_Presentation.pdf  # 하드웨어 실물 사진·코드 포함 발표자료 (PDF)
│   └── Smart_Curtain_Report.docx       # 상세 프로젝트 보고서
└── README.md
```

---

## 6. 사용 기술

- **Hardware**: Raspberry Pi, GY-30(BH1750), SG90 Servo Motor, I2C 16×2 LCD
- **Protocol & Interface**: CoAP (GET / PUT / Observe), I2C, SoftPWM
- **Software**: Java, Pi4J, Java Swing
