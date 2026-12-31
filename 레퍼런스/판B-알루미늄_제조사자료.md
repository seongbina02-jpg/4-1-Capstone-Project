# 제조사 자료

## 1. 재료 물성

| 재료 | 밀도 | 탄성계수 | 시험 기준 | 출처 |
|---|---|---|---|---|
| Al 6061-T6/T651 | 2.70 g/cm³ | 68.9 GPa | AA 대표값 | [Clinton Aluminum](https://clintonaluminum.com/wp-content/uploads/2014/08/Grade-6061-T6-T651-Text-Data1.pdf) |
| Bambu PLA Basic | 1.24 g/cm³ | 2.68 ± 0.13 GPa (X-Y), 2.16 ± 0.09 GPa (Z) | 밀도 ISO 1183, 탄성계수 ISO 527 | [Bambu Lab](https://cdn.shopify.com/s/files/1/0380/5149/files/Bambu_PLA_Basic_Technical_Data_Sheet.pdf) |
| Ultrafuse PLA (출력물) | 1.248 g/cm³ | 2.308 GPa (눕힘), 2.131 GPa (세움) | 밀도 ISO 1183-1, 탄성계수 ISO 527 | [Ultrafuse](https://info.sculpteo.com/hubfs/Material%20documentation/Big%20Rep%20PLA/Ultrafuse_PLA_TDS_EN_v4.3.pdf) |

확인 범위: 원문

- 진동 계산에는 알루미늄 탄성계수를 69 GPa로 반올림해 썼다.
- PLA 값은 폐기한 이전 설계(338 g)를 설명할 때만 쓴다.

## 2. 하우징 벽 두께와 리브 두께

| 자료 | 내용 | 성격 |
|---|---|---|
| [NADCA 2015](https://caldiecast.com/wp-content/uploads/2021/07/NADCA-Engineering-and-Design-Information_IN-2722.pdf), 4A-6쪽 | 다이캐스팅 벽은 보통 0.040~0.200 in (1.016~5.08 mm) | 업계 협회 기준 |
| 같은 자료, 4A-42쪽 | 큰 주조품의 일반 벽 두께 3.5 ± 0.5 mm. 두께 차이는 가장 얇은 벽의 2배 이내 | 업계 협회 기준 |
| [Shaoxing Lian](https://sxlian.com/en/news/53) | 감속기 하우징 벽 "typically 2.5 to 4 mm" | 제조사 홍보 글. 출처 없음 |
| [KastMfg](https://kastdiecast.com/blog/die-casting-wall-thickness-guide/) | 알루미늄 벽 2.0~4.0 mm 권장, 리브 두께는 벽의 60~80 % | 제조사 글. 감속기 전용 아님 |
| [EMP Casting](https://empcasting.com/automotive-parts/transmission-housing) | 변속기 하우징 벽 1.5~2.5 mm | 제조사 글 |

확인 범위: 원문

- 제조사마다 값이 달라 "알루미늄 하우징의 평균 두께"로 인용하면 안 된다.
- 위 자료는 **주조품** 기준이다. 우리 판은 CNC로 깎는 시험판이라 그대로 적용되지 않는다.
- 우리 리브 폭(6 mm)은 바닥(4 mm)의 150 %로, 주조 권장값 60~80 %를 넘는다. 이 판을 그대로 주조할 수 있다고 말하지 않는다.

## 3. 헬리컬 기어: KHK KHG 시리즈

| 항목 | 20L / 20R | 50R | 60L |
|---|---|---|---|
| 위치 | 입력축 / 중간축 | 중간축 | 출력축 |
| 잇수 | 20 | 50 | 60 |
| 피치원 지름 | 30 mm | 75 mm | 90 mm |
| 바깥지름 | 33 mm | 78 mm | 93 mm |
| 축 구멍 | 12 mm | 18 mm | 20 mm |
| 이 너비 | 12 mm | 12 mm | 12 mm |
| 백래시 | 0.08~0.16 mm | 0.10~0.18 mm | 0.10~0.18 mm |
| 굽힘 강도 | 26.3 N·m | 79.6 N·m | 99.1 N·m |
| 면압 강도 | 18.5 N·m | 128 N·m | 191 N·m |
| 무게 | 0.088 kg | 0.63 kg | 0.81 kg |
| 미국 판매가 (재확인 필요) | 각 $80.63 | $149.30 | $179.94 |

- 공통: 축직각 모듈 1.5, 압력각 20°, 비틀림각 21°30′, SCM440, 이 표면 HRC 50~60, JIS N6급
- 출처: [20L](https://catalog.khkgears.us/item/helical-gears/ground-helical-gears-khg/khg1-5-20l) · [20R](https://catalog.khkgears.us/item/helical-gears/ground-helical-gears-khg/khg1-5-20r) · [50R](https://catalog.khkgears.us/item/helical-gears/ground-helical-gears-khg/khg1-5-50r) · [60L](https://catalog.khkgears.us/item/helical-gears/ground-helical-gears-khg/khg1-5-60l)
- 확인 범위: 사양은 원문
- 전체 감속비: 50/20 × 60/20 = 7.5
- J가 붙은 제품 등 가공품은 주문 제작이며 취소와 반품이 안 된다.

## 4. 베어링

| 제품 | 안지름 × 바깥지름 × 폭 | 동정격하중 C | 정정격하중 C0 | 출처 |
|---|---|---|---|---|
| NSK 6002ZZ | 15 × 32 × 9 mm | 6.15 kN | 2.84 kN | [NSK](https://www.oss.nsk.com/6002zz-apn.html) |
| NSK 6201ZZ | 12 × 32 × 10 mm | 6.8 kN | 3.05 kN | [bearingsize.info](https://bearingsize.info/catalogue-online/deep-groove-ball-bearings/bearing-6201zz-nsk-obj152605.html) (제조사가 아닌 카탈로그 사이트) |

확인 범위: 원문

## 5. 모터와 드라이버: MS-60S-200W 세트

| 항목 | 값 |
|---|---|
| 정격 전압 / 전류 | DC 24 V / 12 A |
| 정격 출력 | 200 W |
| 정격 토크 / 순간 최대 토크 | 0.64 / 1.91 N·m |
| 정격 속도 | 3000 r/min |
| 축 지름 / 모터 길이 | 14 mm / 90 mm |
| 전용 드라이버 | BLD-400R4 (세트로만 사용) |
| 판매가 (2026-12-31) | 331,200원 |

- 출처: [모터뱅크 제품 페이지](https://www.motorbank.kr/goods/goods_view.php?goodsNo=1000014285) · [사용설명서](https://motorbank.kr/board/view.php?&bdId=technicaldata&sno=355)
- 확인 범위: 제품 페이지 원문
- 같은 페이지 안에서 엔코더가 2500 cpr과 15비트(32,768펄스)로 다르게 적혀 있다. 구매 전에 판매처에 묻는다.
- 제품 페이지는 "서보모터"라고만 적고 있다. PMSM이 맞는지도 함께 확인한다.

## 6. 부하 브레이크: FZ6A급 단축 파우더 브레이크

| 항목 | 값 |
|---|---|
| 토크 | 6 N·m |
| 전압 / 전류 | DC 24 V / 0.8 A |
| 최고 속도 | 1400 rpm |
| 무게 | 3.5 kg |
| 바깥지름 / 축 지름 | 130 mm / 12 mm |

- 출처: [Ruian Chuangbo Machinery](https://www.cbbmachine.com/product/magnetic-powder-brake-magnetic-powder-clutch/singleshaft-magnetic-powder-brake.html)
- 확인 범위: 원문
- 우리 출력축은 입력 3000 rpm에서 400 rpm이라 최고 속도 안에 있다.
- 이 페이지에는 허용 발열량(W)이 없다. 구매 전에 판매처에 확인한다.
- 실제로 살 제품은 아직 정하지 않았다.

## 7. 실제 전기차 감속기와의 비교

| 항목 | 실제 값 | 우리 시험대 | 출처 |
|---|---|---|---|
| 감속비 | 7.412 (아이오닉 일렉트릭 38.3 kWh) | 7.5 | [현대자동차 제원](https://www.hyundai.news/newsroom/dam/eu/uk/20190808_all-new_ioniq/Hyundai_IONIQ_Electric_Technical_Data.pdf) |
| 입력축–출력축 거리 | 188.85 mm | 108 mm | [현대트랜시스 카탈로그](https://www.hyundai-transys.com/resources/upload/en/product/Powertrain.pdf) |
| 하우징 | 알루미늄 다이캐스팅 | 알루미늄 6061 절삭판 | 현대트랜시스 카탈로그 |

- 확인 범위: 원문
- 현대트랜시스 카탈로그에는 아이오닉 EV용 감속비가 7.432로 적혀 있다. 우리는 완성차 제원의 7.412를 비교값으로 쓴다.
- 크기와 제작 방법이 다르므로, 시험 결과로 실제 차의 감소량(dB)을 말할 수 없다.
