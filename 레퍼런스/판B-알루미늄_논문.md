# 근거 논문

## 1. Ümütlü 외 (2019): 우리 실험과 가장 가까운 논문

- 제목: *Effect of inner stiffeners on vibration and noise levels of gearbox housing without changing the mass*
- 저자: R. C. Ümütlü, B. Hizarci, C. Dalbicer, H. Ozturk, Z. Kiral
- 출처: Journal of Measurements in Engineering, 7(2), 58–66
- 링크: [본문](https://www.extrica.com/article/20337) · [DOI 10.21595/jme.2019.20337](https://doi.org/10.21595/jme.2019.20337)
- 확인 범위: **본문**

| 항목 | 논문의 값 |
|---|---|
| 비교 대상 | 기본형(basic), cross형, cellular형 하우징 |
| 재료 | 알루미늄 중력 주조, Etial-150 (AlSi12Cu2Fe) |
| 바깥 크기 | 205 × 160 × 140 mm (모두 같음) |
| 질량 | 약 5.2 kg, 범위 ±10 g |
| 질량을 맞춘 방법 | 벽 두께를 바꿈 |
| 구동 | 1.5 kW, 3000 rpm 모터를 1500 rpm으로 운전 |
| 부하 | 30 N·m 전자기 브레이크 |
| 방법 | ANSYS 모드 해석, 충격 시험, 운전 시험 |

인용:

> "So as to preserve the mass, wall thicknesses is changed."

> "The basic model of gearbox housing has no stiffener, no longitudinal and transverse webs."

첫 번째 고유진동수:

| 하우징 | 해석 (Hz) | 실험 (Hz) | 차이 |
|---|---|---|---|
| 기본형 | 1986.6 | 1946 | −2.04 % |
| cross형 | 1962.8 | 1882 | −4.11 % |
| cellular형 | 2066 | 1978 | −4.25 % |

결과:

- 운전 진동의 평균과 RMS는 cross형이 가장 낮았다.
- cross형의 소음은 기본형보다 컸고, cellular형의 소음이 가장 낮았다.

**우리 설계에 쓰는 부분:** 리브 없는 기본형을 기준으로 두고, 두께를 바꿔 질량을 맞추는 방법.

**주의할 점**

- 리브를 넣은 cross형은 기본형보다 첫 번째 고유진동수가 낮았다. "리브를 넣으면 고유진동수가 항상 오른다"고 쓰면 안 된다.
- 벽 두께 값과 진동 감소량(dB)은 본문에 숫자로 나오지 않는다.
- 우리는 판 한 장, 논문은 하우징 전체를 비교했다.

## 2. Inoue 외 (2002): 방사형 리브의 근거

- 제목: *Optimum Stiffener Layout for the Reduction of Vibration and Noise of Gearbox Housing*
- 저자: K. Inoue, M. Yamanaka, M. Kihara
- 출처: Journal of Mechanical Design, 124(3), 518–523
- 링크: [DOI 10.1115/1.1480817](https://doi.org/10.1115/1.1480817)
- 확인 범위: **초록**

감속기 하우징의 베어링 위치에 힘을 주고, 유전 알고리즘으로 리브 배치를 찾은 해석 연구다.

> "the optimum stiffener is placed along the line from the point of excitation to a fixed point"

**우리 설계에 쓰는 부분:** 힘이 들어오는 베어링과 고정점인 기둥을 리브로 잇는 이유.

**주의할 점**

- 진동을 가장 줄이는 배치와 소음을 가장 줄이는 배치가 항상 같지는 않다고 했다.
- 초록만 읽어서 하우징 치수와 감소량은 모른다. 본문은 학교 도서관에서 확인해야 한다.

## 3. Inoue 외 (1993): 무게를 고정한 최적화

- 제목: *Optimum Design of a Gearbox for Low Vibration*
- 저자: K. Inoue, D. P. Townsend, J. J. Coy
- 출처: Journal of Mechanical Design, 115(4), 1002–1007
- 링크: [DOI 10.1115/1.2919247](https://doi.org/10.1115/1.2919247)
- 확인 범위: **초록**

NASA Lewis 연구센터의 시험용 감속기를 대상으로, 무게를 일정하게 두고 판의 두께 분포를 바꿔 진동 에너지를 최소화했다.

> "under the constraint condition of constant weight"

**우리 설계에 쓰는 부분:** 무게를 고정한 채 재료의 위치를 바꾸는 접근.

**주의할 점:** 리브 배치가 아니라 두께 분포를 바꾼 연구이고, 초기 판 두께는 초록에 없다.

## 4. Farshi 외 (2023): 전기차 감속기 하우징의 같은 질량 비교

- 제목: *Numerical Study of Noise and Vibration Behaviour of Lightweight Gearbox Housing*
- 저자: K. Farshi, M. Bopp, M. Petersen, T. Gohlke, A. Albers
- 출처: DAGA 2023, Hamburg
- 링크: [본문 PDF](https://pub.dega-akustik.de/DAGA_2023/data/articles/000212.pdf)
- 확인 범위: **본문**

| 하우징 | 질량 | 1차 | 2차 | 3차 | 4차 (Hz) |
|---|---|---|---|---|---|
| 원래 | 2.243 kg | 755 | 868 | 1628 | 1713 |
| case 1: 입력 베어링 근처 리브 제거 | 2.230 kg | 754 | 859 | 1625 | 1689 |
| case 2: 같은 부분의 벽을 얇게 함 | 2.230 kg | 758 | 873 | 1629 | 1720 |

위 고유진동수는 해석값이다. 원래 하우징은 측정값(757, 870, 1611, 1707 Hz)과도 비교했다. 해석에 쓴 감쇠비는 0.3 %이다.

> "The mass of both the created models is the same as 2.230 kg"

**우리 설계에 쓰는 부분:** 질량을 맞춘 뒤 리브와 벽 두께의 영향을 비교하는 방법. 우리 계산의 감쇠비 범위(0.3~2 %)에도 이 논문의 값이 들어간다.

**주의할 점**

- 변화가 작아 고유진동수 차이도 최대 약 1.4 %이다.
- 논문은 질량이 5 % 줄었다고 썼지만 2.243 kg에서 2.230 kg은 약 0.6 % 감소다. 인용할 때는 kg 값을 쓴다.
- 탄성계수가 7700 N/mm²로 적혀 있다. 알루미늄의 일반적인 값(약 70 000 N/mm²)과 10배 가까이 달라 오타로 보이므로 인용하지 않는다.

## 아직 찾지 못한 근거

- 평판 한 장과 리브 판 한 장을 같은 질량으로 비교한 감속기 실험
- 기준 평판을 6 mm로 해야 한다는 논문이나 규격
- 감속기 하우징의 최소 벽 두께를 정한 ISO 규격
