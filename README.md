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

[**큐브 집기**](#-큐브-집기) · [**조립 영상**](#-조립-영상) · [**사진**](#-사진) · [**사양**](#-사양) · [**파일 받기**](#-파일-받기) · [**LeRobot**](#-lerobot에서-쓰기) · [**출력**](#-출력) · [**🛒 부품 목록 (BOM)**](BOM.md)

</div>

> [!NOTE]
> 실제로 출력해서 OMX-AI 팔에 조립한 그리퍼입니다. 이 페이지의 그림과 영상은 모두 같은 설계 데이터로 만든 **3D 렌더링과 시뮬레이션**입니다. 받침판 앞쪽의 L-G01 글자는 본체와 같은 색으로 0.5 mm 파낸 홈입니다. 이 글자와 구동 크랭크의 0점 표시 홈은 공개하면서 새로 넣은 것이라, 이 두 부품은 아직 출력해 보지 않았습니다.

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

https://github.com/user-attachments/assets/c54109a8-4252-42c7-8179-a46189988942

## 🔧 조립 영상

> [!CAUTION]
> **구동 크랭크 옆면의 홈을 XL330 서보 혼의 0점 표시선에 꼭 맞춰 끼우세요.**
> 볼트 구멍이 90도 간격이라 돌려 끼워도 조립됩니다. 그대로 전원을 켜면 링크가 부딪혀 부서질 수 있습니다.

1. 서보 혼 옆면의 표시선을 서보 몸체의 표시선에 맞춥니다. 이 자리가 0점(위치 값 2048)입니다.
2. 혼을 돌리지 않은 채, 크랭크 옆면 아래쪽의 작은 홈이 혼의 표시선 바로 위에 오게 끼웁니다. 위에서 곧장 내리면 카메라 팔에 걸리니, 받침판에서 2~4 mm 띄워 앞에서 밀어 넣은 뒤 내립니다.
3. 조립이 끝나면 토크를 끄고 손으로 끝까지 닫아 봅니다. ID 16의 위치 값이 **2048 근처**면 맞고, 영점을 따로 고칠 필요가 없습니다. 1000쯤 차이 나면 90도 돌아간 것이니 다시 끼웁니다.



<div align="center">
<a href="https://youtu.be/YsV8K9ljFuI"><img src="media/assembly_youtube.jpg" alt="L-G01 조립 방법 영상, 유튜브에서 4K로 보기" width="760"></a>
<br>
<b>▶ 그림을 누르면 유튜브에서 4K로 볼 수 있습니다</b>
</div>

https://github.com/user-attachments/assets/6c2ed015-0f07-4258-8129-b0c6223807f6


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

https://github.com/user-attachments/assets/933ce960-8b4d-4d4f-aa67-b3f1ca204d45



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
> - **프로그램을 켜기 전에 0점을 확인하세요.** 손으로 닫았을 때 ID 16의 위치 값이 2048 근처여야 합니다. 어긋난 채 0점으로 보내면 부품이 부서질 수 있습니다.
> - 서보는 **0 ~ 64°** 안에서만 움직이세요. 벗어나면 링크가 부딪힙니다.
> - 전류 제한은 200 mA쯤에서 시작하세요. 큐브가 미끄러질 때만 조금씩 올립니다.
> - PLA+는 뜨거우면 물러집니다. 서보가 50 °C면 쉬고, 55 °C면 멈추세요.

## 🤖 LeRobot에서 쓰기

0점 표시만 맞춰 조립했다면 영점 수정도, 따로 넣을 파일도 필요 없습니다. **다만 움직임 범위는 직접 막아야 합니다.**

LeRobot은 그리퍼를 전류 기반 위치 모드로 움직입니다. 이 모드에서는 다이나믹셀에 저장한 위치 제한(Min/Max Position Limit)이 적용되지 않고, LeRobot도 따로 막아 주지 않습니다. 64°를 넘는 명령이 가면 링크가 부딪힌 채 계속 밀 수 있습니다.

그래서 팔로워에 `joint_limits`를 꼭 붙이세요.

```bash
lerobot-teleoperate \
  --robot.type=omx_follower \
  --robot.port=/dev/omx_follower \
  --robot.id=omx_follower_arm \
  --robot.joint_limits="{gripper: [48.0, 67.0]}" \
  --teleop.type=omx_leader \
  --teleop.port=/dev/omx_leader \
  --teleop.id=omx_leader_arm
```

| LeRobot 값 | 위치 값 | 그리퍼 |
|:---:|:---:|---|
| 48 | 1966 | 닫힘보다 7° 더 (쥐는 힘을 내는 여유) |
| 50 | 2048 | 닫힘 (0점) |
| 60 | 2457 | 36°, 약 37 mm (리더를 놓았을 때 기본값) |
| 67 | 2743 | 61°, 약 58 mm |

- `lerobot-record`처럼 팔로워를 움직이는 다른 명령에도 똑같이 붙입니다.
- `joint_limits`가 없는 예전 버전이면 LeRobot을 먼저 업데이트하세요.
- 이 값은 LeRobot 코드와 설계 치수로 계산한 것입니다. 처음에는 천천히 움직여 확인하세요.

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
