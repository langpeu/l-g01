<div align="center">

<a href="https://www.youtube.com/@langpeudoit"><img src="media/langpeudoit_logo.png" alt="랑프두잇" width="260"></a>

# 🦾 랑프 그리퍼 L-G01

**ROBOTIS OMX-AI 호환 평행 그리퍼**

*손목 카메라 거치대까지 한 몸으로 만든, 집에서 3D 프린터로 뽑는 교체용 그리퍼*

![호환](https://img.shields.io/badge/호환-OMX--AI_팔로워_(OMX--F)-1c56aa?style=for-the-badge)
![서보](https://img.shields.io/badge/서보-XL330--M288--T-f28c1e?style=for-the-badge)
![벌림](https://img.shields.io/badge/벌림-0~59.8_mm-3f8f4f?style=for-the-badge)
![출력](https://img.shields.io/badge/출력-Bambu_Lab_A1-6b4fa0?style=for-the-badge)
![라이선스](https://img.shields.io/badge/라이선스-CC_BY--NC--SA_4.0-55585c?style=for-the-badge)

<a href="https://www.youtube.com/@langpeudoit"><img src="media/youtube.svg" alt="YouTube Langpeudoit"></a>

<table>
<tr>
<td align="center"><img src="media/cad_iso.png" alt="L-G01 비스듬히 본 모습" width="270"></td>
<td align="center"><img src="media/cad_front.png" alt="L-G01 앞에서 본 모습" width="270"></td>
<td align="center"><img src="media/cad_bottom.png" alt="L-G01 아래에서 본 모습" width="270"></td>
</tr>
</table>

<img src="media/turntable.gif" alt="그리퍼가 한 바퀴 돌면서 여닫히는 모습" width="760">

[**큐브 집기**](#-큐브-집기) · [**조립 영상**](#-조립-영상) · [**사진**](#-사진) · [**사양**](#-사양) · [**파일 받기**](#-파일-받기) · [**출력**](#-출력) · [**🛒 부품 목록 (BOM)**](BOM.md)

</div>

> [!NOTE]
> 실제로 출력해서 OMX-AI 팔에 조립한 그리퍼입니다. 이 페이지의 그림과 영상은 모두 같은 설계 데이터로 만든 **3D 렌더링과 시뮬레이션**입니다. 받침판 앞쪽의 L-G01 글자는 본체와 같은 색으로 0.5 mm 파낸 홈입니다. 공개하면서 새로 넣은 것이라 이 글자가 있는 받침판은 아직 출력해 보지 않았습니다.

## ✨ 한눈에 보기

| | |
|---|---|
| 🤝 **움직임** | 두 손가락이 기울지 않고 나란히 벌어지고 닫히는 평행 링크 |
| ⚙️ **구동** | 순정 그리퍼 서보(ID16, XL330-M288-T)를 그대로 사용. 기어로 양쪽이 함께 움직임 |
| 📏 **벌림** | 0 ~ 59.8 mm. 40 mm 큐브를 기준으로 설계 |
| 📷 **카메라** | 32 × 32 mm USB 카메라 자리가 받침판과 한 몸 |
| 🧽 **잡는 면** | 2 mm EVA 폼 패드 |
| 🔩 **장착** | 순정과 같은 자리(5번 관절 혼)에 M2 볼트 4개 |
| 🖨️ **출력** | 부품 17개, PLA+ 약 54 g, 약 3시간 15분 (Bambu Lab A1, 서포트 포함) |

## 📦 파일 받기

도면까지 모두 공개합니다. 마음껏 뽑고 고쳐 쓰세요.

| 파일 | 쓰는 곳 |
|---|---|
| [🛒 BOM.md](BOM.md) | 부품 목록과 구매 링크 (볼트, 너트, 나사, 필라멘트, EVA 폼) |
| [L-G01_print_BambuA1.3mf](files/L-G01_print_BambuA1.3mf) | 뱀부 스튜디오에서 열어 바로 출력 (판 2장, 설정 포함) |
| [L-G01_gripper.step](files/L-G01_gripper.step) | CAD에서 열어 고치기 (서보, 카메라, 볼트까지 조립된 상태) |
| [omx_f_l_g01.urdf](simulation/omx_f_L-G01) | Isaac Sim, MuJoCo용 OMX-F 팔 + L-G01 |
| [SPEC.md](SPEC.md) | 관절 각도, 계산식, 카메라 위치 같은 상세 사양 |

## 🎯 큐브 집기

<div align="center">
<img src="media/pick.gif" alt="OMX-F 팔에 단 L-G01이 40 mm 큐브를 집어 옮기는 시뮬레이션" width="720">
</div>

OMX-F 팔에 L-G01을 달고 40 mm, 25 g 큐브를 집어 옮기는 물리 시뮬레이션(MuJoCo)입니다. 그리퍼 토크는 0.12 N·m로 제한했습니다. 실제 로봇에서도 똑같이 된다는 뜻은 아닙니다.

[▶️ 큰 영상 (MP4)](media/pick.mp4)

## 🔧 조립 영상

<div align="center">
<img src="media/assembly.gif" alt="부품이 차례로 조립되는 영상" width="640">
</div>

[▶️ 원래 속도로 보기 (MP4, 2분 5초, 한글 자막)](media/assembly.mp4) · 영상에서는 부품을 구분하기 쉽게 색을 나눠 칠했습니다. 실제로는 모두 한 가지 색으로 출력합니다.

<details>
<summary><b>단계별 사진 10장 펼치기</b></summary>
<br>
<table>
<tr>
<td><img src="media/steps/step01.jpg" alt="1단계 손가락에 너트와 폼 붙이기" width="400"></td>
<td><img src="media/steps/step02.jpg" alt="2단계 오른쪽 뭉치 조립" width="400"></td>
</tr>
<tr>
<td><img src="media/steps/step03.jpg" alt="3단계 왼쪽 뭉치 조립" width="400"></td>
<td><img src="media/steps/step04.jpg" alt="4단계 받침판을 로봇 손목에 달기" width="400"></td>
</tr>
<tr>
<td><img src="media/steps/step05.jpg" alt="5단계 서보 달기" width="400"></td>
<td><img src="media/steps/step06.jpg" alt="6단계 오른쪽 뭉치를 서보 혼에 고정" width="400"></td>
</tr>
<tr>
<td><img src="media/steps/step07.jpg" alt="7단계 1번 부싱과 왼쪽 뭉치 끼우기" width="400"></td>
<td><img src="media/steps/step08.jpg" alt="8단계 덮개판 조이기" width="400"></td>
</tr>
<tr>
<td><img src="media/steps/step09.jpg" alt="9단계 카메라 달기" width="400"></td>
<td><img src="media/steps/step10.jpg" alt="10단계 움직여 보기" width="400"></td>
</tr>
</table>
</details>

## 📸 사진

<table>
<tr>
<td align="center"><img src="media/view_front.jpg" alt="앞" width="270"><br><b>앞</b></td>
<td align="center"><img src="media/view_side.jpg" alt="옆" width="270"><br><b>옆</b></td>
<td align="center"><img src="media/view_back.jpg" alt="뒤" width="270"><br><b>뒤</b></td>
</tr>
<tr>
<td align="center"><img src="media/view_top.jpg" alt="위" width="270"><br><b>위</b></td>
<td align="center"><img src="media/view_bottom.jpg" alt="아래" width="270"><br><b>아래</b></td>
<td align="center"><img src="media/view_iso.jpg" alt="비스듬히" width="270"><br><b>비스듬히</b></td>
</tr>
<tr>
<td align="center"><img src="media/wrist.jpg" alt="손목 연결부" width="270"><br><b>손목 연결부</b></td>
<td align="center"><img src="media/links.jpg" alt="링크 구조" width="270"><br><b>링크 구조</b></td>
<td align="center"><img src="media/exploded.jpg" alt="분해도" width="270"><br><b>분해도</b></td>
</tr>
</table>

### 분해해 보기

<div align="center">
<img src="media/explode.gif" alt="부품이 나뉘었다가 다시 합쳐지는 모습" width="640">
</div>

[▶️ 큰 영상 (MP4)](media/explode.mp4)

## 📐 사양

<div align="center">
<img src="media/gap.jpg" alt="서보 각도에 따른 벌림" width="640">
</div>

기준점은 5번 관절 혼의 중심이고, X는 손끝 방향입니다.

| 서보 각도 | 벌림 | 잡는 중심 X | 닫힘에서 더한 위치 값 |
|:---:|:---:|:---:|:---:|
| 0° | 0 mm (닫힘) | 77.9 mm | 0 |
| 39.3° | 40 mm (큐브) | 75.3 mm | +447 |
| 57.1° | 55 mm (접근) | 69.8 mm | +650 |
| 64° | 59.8 mm (최대) | 67.1 mm | +728 |

| 무게 (계산값) | 순정 | L-G01 |
|---|:---:|:---:|
| 5번 관절에 걸리는 총무게 (서보, 카메라 포함) | 약 68 g | 약 93 g |

> [!WARNING]
> - **전원을 켜기 전에 ID16의 영점을 먼저 맞추세요.** 닫힌 자세가 0°여야 합니다. 맞추지 않고 영점으로 보내면 부품이 부서질 수 있습니다.
> - 서보는 **0 ~ 64°** 안에서만 움직이세요. 벗어나면 링크가 부딪힙니다.
> - 전류 제한은 200 mA쯤에서 시작하세요. 큐브가 미끄러질 때만 조금씩 올립니다.
> - PLA+는 뜨거우면 물러집니다. 서보가 50 °C면 쉬고, 55 °C면 멈추세요.

## 🧱 출력

<div align="center">
<img src="media/print_plates.jpg" alt="출력판 두 장의 배치" width="760">
</div>

| 판 | 내용 | 시간 | 필라멘트 | 서포트 |
|:---:|---|:---:|:---:|:---:|
| 1 | 움직이는 부품 16개 | 1시간 31분 | 26 g | 없음 |
| 2 | 받침판 1개 (옆으로 세워서) | 1시간 44분 | 28 g | 있음 |

Bambu Lab A1, 0.4 mm 노즐, eSUN PLA+ 기준입니다. 끼워맞춤은 0.03 mm 차이로도 달라지니, 다른 프린터에서는 1번 부싱처럼 작은 부품부터 뽑아 맞춰 보세요.

<div align="center">
<img src="media/parts.jpg" alt="출력 부품 11종" width="760">
</div>

나사, 너트, 폼 같은 나머지 부품은 **[🛒 BOM.md](BOM.md)** 에 정리했습니다.

## 🧪 강도 해석

부품마다 힘을 주었을 때 어디가 약한지 컴퓨터로 계산한 결과입니다. 붉을수록 그 부품 안에서 힘이 많이 몰리는 곳입니다.

<details>
<summary><b>해석 18가지 펼치기</b></summary>
<br>
<div align="center">
<img src="media/stress.jpg" alt="강도 해석 18가지" width="760">
</div>
</details>

- 목표는 안전율 2 이상입니다. 18가지 모두 넘었고, 가장 낮은 곳은 받침판 축 자리(2.2)입니다.
- **손끝을 위로 13 N으로 밀면** 변형이 0.56 mm로, 목표 0.5 mm를 조금 넘습니다.
- 출력 품질, 열, 반복 하중은 계산에 넣지 않은 **추정값**입니다. 받침판, 덮개판, 1번 부싱은 L-G01 글자와 최종 치수를 넣어 계산했습니다.

## 📄 라이선스

L-G01의 설계, 그림, 영상은 [CC BY-NC-SA 4.0](LICENSE)입니다.

- 개인이 만들고 고치고 공유하는 것은 자유입니다. **랑프두잇 L-G01**이라고 출처를 밝혀 주세요.
- **판매 같은 상업적 이용은 안 됩니다.** 필요하면 이슈로 문의해 주세요.
- 고쳐서 공유할 때는 같은 라이선스를 붙여 주세요.
- `simulation` 폴더의 순정 팔 모델은 ROBOTIS의 것이며 [Apache-2.0](simulation/omx_f_L-G01/LICENSE_open_manipulator)을 따릅니다.

## 🙏 출처

- 순정 팔과 손목 3D 모델: [ROBOTIS-GIT/open_manipulator](https://github.com/ROBOTIS-GIT/open_manipulator) (Apache-2.0)
- L-G01은 개인이 만든 호환 부품이며, **ROBOTIS의 공식 제품이 아닙니다.** OMX, DYNAMIXEL은 ROBOTIS의 이름입니다.
