# OMX-F + 랑프 그리퍼 L-G01 (URDF)

`omx_f_l_g01.urdf` 하나에 순정 OMX-F 팔(link0~link4)과 새 그리퍼(link5부터)가 함께 들어 있다.
메시는 상대 경로(`meshes/`)라서 폴더째 옮겨 쓰면 된다.

## Isaac Sim에서 불러오기

1. URDF 가져오기에서 `omx_f_l_g01.urdf`를 고른다.
2. 베이스는 고정(Static / Fixed Base).
3. **mimic 관절을 살린다.** 버전에 따라 "Parse Mimic Joint Tag"를 켜거나 "Ignore Mimic"을 끈다.
4. Self Collision은 끈다. 기어와 관절이 서로 겹쳐 있다.
5. 큐브와 폼 패드에 마찰 재질을 준다 (시험값 0.8).

## 관절

| 이름 | 역할 | 범위 (rad) |
|---|---|---|
| joint1 ~ joint5 | 팔, 순정과 같음 | 순정 값 그대로 |
| **gripper_joint_1** | 그리퍼 서보. **이것만 구동** | 0(닫힘) ~ 1.117(벌림) |
| gripper_joint_2 | 종동 크랭크, 따라 돎 (x -1) | |
| outer_link_right_joint / left | 바깥 링크, 따라 돎 (x 1 / x -1) | |
| finger_right_joint / left | 손가락을 나란히 유지 (x -1 / x 1) | |

- 40 mm 큐브를 잡는 각도: 0.686 rad (39.3도)
- 그리퍼 드라이브 최대 토크는 **0.07 ~ 0.12 Nm**로 둔다. URDF의 0.52는 서보의 한계값이고, 0.25로 시험하니 큐브가 튕겨 나갔다.

## 실물 서보 (ID16)

닫힌 자세가 0 rad(원시값 2048)이 되도록 Homing Offset을 먼저 맞춘다. 맞추기 전에는 launch를 실행하지 않는다.
0 rad = 2048, 55 mm 벌림 = 2698, 기계 한계 64도 = 2776.

## 기준 프레임

- `end_effector_link`: 40 mm 큐브를 잡았을 때 두 패드의 중심. link5에서 X 75.25 mm (순정은 91.93).
- `camera_optical_frame`: 렌즈 앞면, Z가 보는 방향, X가 화면 오른쪽, Y가 화면 아래. 위치는 추정이라 실물 보정값으로 바꿔 쓴다.

## 확인한 것 / 못 한 것

- 확인: 관절 구조, 각도별 벌림(0 / 40.0 / 55.0 / 59.8 mm), MuJoCo에서 40 mm 25 g 큐브를 집고 팔을 움직여도 유지됨 (0.07, 0.12 Nm).
- 못 함: Isaac Sim에서 직접 불러오기. 질량은 추정값이다.

순정 팔 메시와 관절 값: ROBOTIS open_manipulator (Apache-2.0, LICENSE_open_manipulator).
