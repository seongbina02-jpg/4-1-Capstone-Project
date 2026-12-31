# 레퍼런스

연구계획서가 인용하는 자료 전체다. "쓰는 곳"은 우리 계획서에서 그 자료에 기대는 내용이다. 논문 PDF는 올리지 않았다.

## 1. 하우징 형상 선행 연구
| 자료 | 내용 | 쓰는 곳 |
|---|---|---|
| [Inoue 외, ASME J. Mech. Des. 124(3):518, 2002](https://doi.org/10.1115/1.1480817) | 기어박스 리브 배치 최적화(해석), 결과에서 배치 규칙을 제시 | 규칙 리브(2번 판)의 출처. 우리 문제와 같은 꼴. 연구 질문 3의 근거 |
| [Son 외, Appl. Sci. 9(21):4571, 2019](https://doi.org/10.3390/app9214571) | 리브 폭에 따른 강성 비교(해석). 리브 질량이 15.2 g으로 같아도 강성 증가율이 34.5%에서 24.6%까지 달라짐 | "질량을 더하지 않고 배치만으로 바꿀 여지가 있다"의 근거 |
| [Son 외, Appl. Sci. 10(23):8414, 2020](https://doi.org/10.3390/app10238414) | 7 kW 감속기 하우징 위상 최적화, 해석 2.7 ~ 9.7 dB 저감(질량 +12%). 하우징 고유진동수 813, 1,238 Hz가 맞물림 성분과 만남 | 문제 배경, 규모 비교(200 W 대 7 kW) |
| [Kim 외, Sci. Rep. 14:4145, 2024](https://doi.org/10.1038/s41598-024-54606-8) | 실측으로 보정한 모델에 위상 최적화, 해석 2.43 dB(A). 고유진동수 일치 6% | 모델 타당성 기준(③)의 참고값, 방법 계열 |
| [Liu 외, Chin. J. Mech. Eng. 35:130, 2022](https://doi.org/10.1186/s10033-022-00801-5) | 형상 최적화 후 제작, 실측 9.41 dB(A) 저감(질량 증가) | 제작과 측정까지 한 사례 |
| [Figlus 외, Sensors 19(19):4240, 2019](https://doi.org/10.3390/s19194240) | 하우징 재료만 바꿔 측정, 최대 3 dB | 부품 하나만 바꿔 측정하는 방식의 사례 |

비교 정리는 [선행연구-비교표.md](선행연구-비교표.md).

## 2. 기어 쪽 연구와 소음 목표
| 자료 | 쓰는 곳 |
|---|---|
| [Hou 외, Appl. Acoust. 240:110955, 2025](https://doi.org/10.1016/j.apacoust.2025.110955) | 개발 사례의 기어 소음 목표: 배경 소음보다 15 dB 낮게 |
| [Zhao 외, 机械传动 45(3), 2021](https://doi.org/10.16578/j.issn.1004.2539.2021.03.004) | 감속기 역방향 분석 사례 |
| [An 외, 机械传动 43(9), 2019](https://doi.org/10.16578/j.issn.1004.2539.2019.09.013) | 감속기 치형 역방향 수정 사례 |
| [이현구 외, 한국소음진동공학회논문집 21(7), 2011](https://koreascience.kr/article/JAKO201122852778450.page) · [26(4), 2016](https://koreascience.or.kr/article/JAKO201627939306440.page) | 양산에서는 라인 종단 검사에서 진동 신호로 합격을 판정 |

## 3. 연구실의 역설계 연구
- Park, Lee, Park, "Physics-guided generative framework for inverse design of acoustic scattering objects", ICSV31, 2025. 같은 틀(실제 문제 → 기존 해법 → 기준선 재현 → 제작 확인)을 구조 진동에 옮긴다.

## 4. 측정과 판정의 근거
| 자료 | 쓰는 곳 |
|---|---|
| [ISO/DIS 3744 4.2.1 (공개 초안판)](https://cdn.standards.iteh.ai/samples/38424/576cd826678a457687bff9db61c3205a/ISO-DIS-3744.pdf) | 판정 ①: 신호가 배경보다 6 dB 이상(15 dB 바람직). 소음 규격을 준용 |
| [ISO 5725:1986 3.1.9, 식 (4)](https://cdn.standards.iteh.ai/samples/11832/feb6011d9d1a4cc09f1ffd86144c5d91/ISO-5725-1986.pdf) | 판정 ④의 95%, 판정 ⑤의 반복성 한계 r = 2.8 × s |
| [ISO 8579-1:2002 (미리보기)](https://cdn.standards.iteh.ai/samples/24327/ae53cb79154b49fb893697ab82b3eb71/ISO-8579-1-2002.pdf) | 기어 장치 소음 측정 규격 |
| [McNelis 외, NASA/TM-2002-211692, 2002](https://ntrs.nasa.gov/api/citations/20020062759/downloads/20020062759.pdf) | 판정 ③: 고유진동수 일치 1차 ±5%, 고차 ±10% |

규격은 공개된 판에서 문구를 확인했다. 현행판과 다를 수 있다.

## 5. 시험 장치
| 자료 | 쓰는 곳 |
|---|---|
| [Oswald 외, NASA TM 105330, 1992](https://ntrs.nasa.gov/api/citations/19920016153/downloads/19920016153.pdf) | 판 하나의 응답만 보는 측정 방식(윗판 63곳 진동, 마이크로폰 75 mm) |
| [Jacobson 외, NASA TM 107226, 1996](http://www.vibrationdata.com/tutorials/TM-107226.pdf) | 기어 소음 시험 장치 |
| [KHK KHG 헬리컬 기어 규격과 가격](https://catalog.khkgears.us/viewitems/helical-gears/ground-helical-gears-khg) | 기어 제원(모듈 1.5, 비틀림각 21.5°)과 예산 |
| [아이오닉 일렉트릭 제원](https://www.hyundai.news/newsroom/dam/eu/uk/20190808_all-new_ioniq/Hyundai_IONIQ_Electric_Technical_Data.pdf) | 감속비 7.412 (우리 장치 7.5) |
| [현대트랜시스 카탈로그](https://www.hyundai-transys.com/resources/upload/en/product/Powertrain.pdf) | 전기차 감속기 구성 |

## 6. 판 B 알루미늄 안의 근거
[설계기준/판B_설계기준.md](../설계기준/판B_설계기준.md)에서 쓴 근거를 인용문, 수치, 확인 범위와 함께 정리했다.

| 파일 | 내용 |
|---|---|
| [판B-알루미늄_설계근거.md](판B-알루미늄_설계근거.md) | 설계 결정마다 어떤 근거가 있는지, 338 g 계산 내역 |
| [판B-알루미늄_논문.md](판B-알루미늄_논문.md) | 같은 질량 비교와 리브 배치 논문 4편 |
| [판B-알루미늄_제조사자료.md](판B-알루미늄_제조사자료.md) | 재료 물성, 벽 두께, 기어·베어링·모터·브레이크 사양 |
