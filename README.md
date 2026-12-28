# DAISY_VAC_E Firmware Releases

STM32F405RGT6 + LAN9252 기반 **EtherCAT 슬레이브 산업용 I/O 모듈** `DAISY_VAC_E`의
펌웨어 바이너리 배포 저장소입니다.

> 이 저장소는 **빌드 산출물 배포 전용**입니다. 펌웨어 소스 코드는 별도의 비공개 저장소에서 관리됩니다.
> 모든 파일은 로그인 없이 익명으로 다운로드할 수 있습니다.

## 보드 구분 (FRONT / BACK)

동일한 소스에서 I/O 매핑이 다른 두 가지 바이너리가 빌드됩니다. **대상 보드에 맞는 파일을 사용해야 합니다.**

| 보드 | 빌드 정의 | 파일 접두사 |
|---|---|---|
| FRONT | `USE_FRONT` | `DAISY_VAC_E_Front` |
| BACK | `USE_BACK` | `DAISY_VAC_E_Back` |

## 파일 이름 규칙

파일 이름에 **릴리스 버전이 들어갑니다.**

```
DAISY_VAC_E_<보드>_<버전>.<확장자>      예) DAISY_VAC_E_Front_v2.0.0.hex
```

받아 둔 파일만 보고도 어느 버전인지 알 수 있고, 여러 버전을 한 폴더에 모아도
서로 덮어쓰지 않습니다.

**게시된 모든 릴리스가 이 규칙을 따릅니다.** 규칙 도입 전에 올라간 `v1.0.0`도
2026-08-08에 같은 형식으로 이름을 바꿨습니다 — 재업로드가 아니라 이름만 바꾼 것이라
파일 내용과 SHA-256은 그대로입니다. 옛 이름(`DAISY_VAC_E_Front.hex`)으로 된
다운로드 주소는 더 이상 열리지 않습니다.

## 최신 버전 다운로드

파일 이름이 버전마다 달라지므로 **`releases/latest/download/<파일명>` 형태의 고정 링크는
쓸 수 없습니다.** 아래 셋 중 하나를 쓰십시오.

1. **[최신 릴리스 페이지](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/latest)** 에서 직접 내려받기
2. 이 문서 아래 [릴리스 노트](#릴리스-노트) 표의 링크 (버전별 `hex` · `bin` · `elf`)
3. 스크립트에서는 **API로 최신 태그를 먼저 구해** 이름을 만듭니다 (인증 불필요)

```bash
# 예: BACK 보드 최신 .hex 내려받기
REPO=pjy4617/DAISY_VAC_E-firmware
TAG=$(curl -sL "https://api.github.com/repos/$REPO/releases/latest" | jq -r .tag_name)
curl -L -O "https://github.com/$REPO/releases/download/$TAG/DAISY_VAC_E_Back_$TAG.hex"
```

파일명을 조립하지 않고 **자산 주소를 그대로 받는 방법**이 더 안전합니다.
이름 규칙이 나중에 또 바뀌어도 스크립트를 고칠 필요가 없습니다.

```bash
curl -sL "https://api.github.com/repos/$REPO/releases/latest" \
  | jq -r '.assets[] | select(.name | test("_Back(_.*)?\\.hex$")) | .browser_download_url' \
  | xargs curl -L -O
```

특정 버전이 필요하면 태그와 파일명을 함께 지정합니다.

```bash
curl -L -O https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Back_v2.0.0.hex
```

## 플래시 방법

[STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)의 CLI를 사용합니다.

```bash
# .hex — 주소가 파일에 포함되어 있어 주소 지정이 필요 없습니다 (권장)
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Back_v2.0.0.hex -hardRst -rst --start

# .bin — 플래시 시작 주소를 반드시 명시해야 합니다
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Back_v2.0.0.bin 0x08000000 -hardRst -rst --start
```

## 무결성 검증

각 릴리스 노트에 모든 파일의 SHA-256 해시가 기록되어 있습니다.

```bash
sha256sum DAISY_VAC_E_Back_v2.0.0.hex
```

<!-- 아래 구간은 릴리스 게시 시 GitHub Actions가 자동으로 갱신합니다. 직접 수정하지 마세요. -->
<!-- RELEASES:START -->

## 릴리스 노트

| 버전 | 게시일 | FRONT | BACK |
|---|---|---|---|
| [v4.0.0](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/tag/v4.0.0) | 2026-12-28 | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v4.0.0/DAISY_VAC_E_Front_v4.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v4.0.0/DAISY_VAC_E_Front_v4.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v4.0.0/DAISY_VAC_E_Front_v4.0.0.elf) | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v4.0.0/DAISY_VAC_E_Back_v4.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v4.0.0/DAISY_VAC_E_Back_v4.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v4.0.0/DAISY_VAC_E_Back_v4.0.0.elf) |
| [v3.0.0](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/tag/v3.0.0) | 2026-10-07 | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v3.0.0/DAISY_VAC_E_Front_v3.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v3.0.0/DAISY_VAC_E_Front_v3.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v3.0.0/DAISY_VAC_E_Front_v3.0.0.elf) | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v3.0.0/DAISY_VAC_E_Back_v3.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v3.0.0/DAISY_VAC_E_Back_v3.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v3.0.0/DAISY_VAC_E_Back_v3.0.0.elf) |
| [v2.0.0](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/tag/v2.0.0) | 2026-08-08 | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Front_v2.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Front_v2.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Front_v2.0.0.elf) | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Back_v2.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Back_v2.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v2.0.0/DAISY_VAC_E_Back_v2.0.0.elf) |
| [v1.0.0](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/tag/v1.0.0) | 2026-08-06 | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v1.0.0/DAISY_VAC_E_Front_v1.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v1.0.0/DAISY_VAC_E_Front_v1.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v1.0.0/DAISY_VAC_E_Front_v1.0.0.elf) | [hex](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v1.0.0/DAISY_VAC_E_Back_v1.0.0.hex) · [bin](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v1.0.0/DAISY_VAC_E_Back_v1.0.0.bin) · [elf](https://github.com/pjy4617/DAISY_VAC_E-firmware/releases/download/v1.0.0/DAISY_VAC_E_Back_v1.0.0.elf) |

<details>
<summary><b>v4.0.0</b> 상세 노트</summary>

### 변경 사항

- **진공 센서 값의 중앙값 필터와 지수평균 필터를 삭제했습니다.** 1 ms 안에서 8번 읽어 평균 내는 처리만 남습니다.
  솔레노이드를 전환한 뒤 진공 값이 90 % 까지 따라오는 시간이 약 91~94 ms 에서 65~69 ms 로 줄었습니다 (FRONT 보드 실측).
- SDO `0x2000`(필터 세기 설정)은 사전에 남아 있지만 값을 써도 동작이 달라지지 않습니다.
- SDO `0x100A`(소프트웨어 버전)가 `4.0` 으로 읽힙니다.
- FRONT 는 실제 보드에서 동작을 확인했습니다. BACK 은 빌드만 확인했습니다.

### 빌드 정보

| 항목 | 값 |
|---|---|
| 소스 커밋 | `65575cd (dirty)` (`main`) |
| 빌드 프리셋 | `Debug-Front` (FRONT) / `Debug-Back` (BACK) |
| 빌드 시각 | 2026-12-28 15:15:59 KST |
| 타깃 MCU | STM32F405RGT6 |
| EtherCAT ESC | LAN9252 |
| 툴체인 | GCC: (GNU Tools for STM32 14.3.rel1.20251027-0700) 14.3.1 20250623 |

### 산출물 (SHA-256)

| 파일 | 크기 | SHA-256 |
|---|---:|---|
| `DAISY_VAC_E_Front_v4.0.0.elf` | 1.5M | `b5c72e7e63be405691fe12f1fb153668ca090689a5760c88b32a8702dd885764` |
| `DAISY_VAC_E_Back_v4.0.0.elf` | 1.5M | `4ca292db42a8774fc4e9a163aeef1698bde75c10c582471dd8b6ea72caf4582a` |
| `DAISY_VAC_E_Front_v4.0.0.bin` | 41.5K | `63833628989925b3eb9569b5323aed355f5aa63f01df81a274db5abc744c31e6` |
| `DAISY_VAC_E_Back_v4.0.0.bin` | 42.0K | `9387982fe57126e6802fcce673d542fd5a657025bd1bc9b93f9bf59a9f642fc8` |
| `DAISY_VAC_E_Front_v4.0.0.hex` | 116.8K | `c011a89c3d02a1d7012e33e04dd3e7aa0efdec63949e526a40e78fd4ec49710c` |
| `DAISY_VAC_E_Back_v4.0.0.hex` | 118.2K | `80943aa57e4c6962ca320c8af4f0d6978f757e8859b0ba51a55111bdf4c38011` |

### 플래시

```bash
# BACK 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Back_v4.0.0.hex -hardRst -rst --start
# FRONT 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Front_v4.0.0.hex -hardRst -rst --start
```

> FRONT/BACK 바이너리는 I/O 매핑이 다릅니다. 보드에 맞는 파일을 사용하세요.

</details>

<details>
<summary><b>v3.0.0</b> 상세 노트</summary>

### 변경 사항

- **진공 센서 ADC 필터 응답이 2배 빨라졌습니다.** 필터 출력 갱신 주기가
  0.88 ms → 0.44 ms로 줄어, 마스터가 0.5 ms 주기로 읽을 때 매 주기 새 값이
  올라갑니다. 기존에는 같은 값이 두 번씩 반복되고 응답도 느렸습니다.
- 계단 입력 90% 도달 시간 — 기본값(`0x2000` = 4): **33.4 ms → 16.7 ms**,
  `0x2000` = 2: **9.7 ms → 4.8 ms**.
- **대가로 노이즈가 약 1.4배 늘어납니다.** 평균에 쓰는 샘플 수가 절반이 되기
  때문입니다(오버샘플 32 → 16 스캔). 노이즈가 문제가 되면 `0x2000`(EMA 계수)을
  올려 보정하십시오.
- 필터 처리를 `APPL_Application()`에서 **ADC DMA Half/Full 콜백으로 이동**했습니다.
  EtherCAT 동기 모드와 무관하게 일정 주기로 돌고, 누산기를 건드리는 코드가 한
  컨텍스트에 모여 인터럽트 간 경합이 없습니다.
- EtherCAT **PDO 구성과 오브젝트 딕셔너리는 변경이 없습니다** — v2.0.0에서 그대로
  교체해 쓸 수 있고, 마스터 쪽 설정을 고칠 필요가 없습니다.

> 필터의 시간 상수가 바뀌므로 공정에서 측정값의 응답·노이즈 특성이 달라집니다.
> v2.0.0 기준으로 임계값을 조정해 둔 설비는 재확인을 권장합니다.

> **펌웨어 소스 기준 커밋:** 아래 "빌드 정보"의 `d5675c1`은 로컬 병합 커밋이며,
> 펌웨어 소스(`Core/`·`Port/`)는 비공개 저장소 `main`의 **`8fceeb7`** 과 바이트 단위로
> 동일합니다. 두 커밋의 차이는 문서 파일뿐입니다.

### 빌드 정보

| 항목 | 값 |
|---|---|
| 소스 커밋 | `d5675c1` (`main`) |
| 빌드 프리셋 | `Debug-Front` (FRONT) / `Debug-Back` (BACK) |
| 빌드 시각 | 2026-10-08 03:13:58     |
| 타깃 MCU | STM32F405RGT6 |
| EtherCAT ESC | LAN9252 |
| 툴체인 | arm-none-eabi-gcc.exe (GNU Tools for STM32 14.3.rel1.20251027-0700) 14.3.1 20250623 |

### 산출물 (SHA-256)

| 파일 | 크기 | SHA-256 |
|---|---:|---|
| `DAISY_VAC_E_Front_v3.0.0.elf` | 1.5M | `5f99e37b9898d35d375641eb1f746db8c9bbc0fcf5f8c72c0461411c385a7c06` |
| `DAISY_VAC_E_Back_v3.0.0.elf` | 1.5M | `c9feafc2a1c6f18f79d16450ea45a82831ec560d6354a0edaba2a8429b09ecab` |
| `DAISY_VAC_E_Front_v3.0.0.bin` | 41.9K | `1068e31945132e0ecf0b6b3cbd3ebe217825553704f9c34a46c9ab9bdf5be0c2` |
| `DAISY_VAC_E_Back_v3.0.0.bin` | 42.4K | `b1a6b440bd0e00e2709d9d540726c54ac3f24494715540d425ee88afc80c761d` |
| `DAISY_VAC_E_Front_v3.0.0.hex` | 117.9K | `2e1917c518e38daedee7e433bc24d9a319812c9c02a9dea963fa6fe38a7a4d6f` |
| `DAISY_VAC_E_Back_v3.0.0.hex` | 119.3K | `82fd9365b53fbc34ff239dbf526b321e612ac1046ee60aaf011fa639750b4963` |

### 플래시

```bash
# BACK 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Back_v3.0.0.hex -hardRst -rst --start
# FRONT 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Front_v3.0.0.hex -hardRst -rst --start
```

> FRONT/BACK 바이너리는 I/O 매핑이 다릅니다. 보드에 맞는 파일을 사용하세요.

</details>

<details>
<summary><b>v2.0.0</b> 상세 노트</summary>

### 변경 사항

- **릴리스 파일 이름에 버전을 넣었습니다** — `DAISY_VAC_E_<보드>_<버전>.<확장자>`
  (예: `DAISY_VAC_E_Front_v2.0.0.hex`). 받아 둔 파일만 보고 버전을 알 수 있고,
  여러 버전을 한 폴더에 모아도 서로 덮어쓰지 않습니다.
- **펌웨어 바이너리 내용은 v1.0.0과 동일합니다.** 클린 재빌드로 6개 산출물의
  SHA-256이 그대로 재현되는 것을 확인했습니다. 이번 릴리스의 변경은 배포 파일명
  규칙에 한정되며 동작 변경은 없습니다.
- 파일 이름이 버전마다 달라지므로 `releases/latest/download/<파일명>` 형태의 고정
  링크는 더 이상 쓸 수 없습니다. 스크립트에서는 API로 자산 주소를 조회하십시오
  (README "최신 버전 다운로드" 참고).

> 소스 커밋의 `dirty` 표기는 펌웨어 소스가 아니라, 같은 저장소에 아직 커밋되지 않은
> 별도 도구 폴더 때문입니다. `Core/`·`Port/`·`Drivers/`·`Ethercat/` 는 clean 상태입니다.

### 빌드 정보

| 항목 | 값 |
|---|---|
| 소스 커밋 | `ebb8eea (dirty)` (`feat/imp-gui-test`) |
| 빌드 프리셋 | `Debug-Front` (FRONT) / `Debug-Back` (BACK) |
| 빌드 시각 | 2026-08-08 10:18:33 KST |
| 타깃 MCU | STM32F405RGT6 |
| EtherCAT ESC | LAN9252 |
| 툴체인 | GCC: (GNU Tools for STM32 14.3.rel1.20251027-0700) 14.3.1 20250623 |

### 산출물 (SHA-256)

| 파일 | 크기 | SHA-256 |
|---|---:|---|
| `DAISY_VAC_E_Front_v2.0.0.elf` | 1.5M | `3699df053f756f3ecb923ee69d0bba52bb1efd314f137e60e0bb2a0b4afb08ec` |
| `DAISY_VAC_E_Back_v2.0.0.elf` | 1.5M | `00bc485c37ed9b34dc608390e587bba30a9aeddc5a973b182f9b995a7885c611` |
| `DAISY_VAC_E_Front_v2.0.0.bin` | 42.0K | `23c4216592d58d8af07dc51d50a2a9a87e7b1bf03f31d262a3b12b866b827dde` |
| `DAISY_VAC_E_Back_v2.0.0.bin` | 42.5K | `38a7df020991e3625d9c7e23e1c97599b985f8bb019d8473fc22668d6b988df9` |
| `DAISY_VAC_E_Front_v2.0.0.hex` | 118.1K | `07d621d91b131cd208cd30787e036b1349032eb8248221248da28b5d503d26d1` |
| `DAISY_VAC_E_Back_v2.0.0.hex` | 119.5K | `ed0c3b05e15fee635fe95b6ed3faebd4f854801b539d7b6e86e1edb67ea36b87` |

### 플래시

```bash
# BACK 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Back_v2.0.0.hex -hardRst -rst --start
# FRONT 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Front_v2.0.0.hex -hardRst -rst --start
```

> FRONT/BACK 바이너리는 I/O 매핑이 다릅니다. 보드에 맞는 파일을 사용하세요.

</details>

<details>
<summary><b>v1.0.0</b> 상세 노트</summary>

> **2026-08-08 — 첨부 파일 이름 변경.** 배포 파일명 규칙(`v2.0.0`에서 도입)에 맞춰 이 릴리스의
> 첨부 이름에도 버전을 넣었습니다 (`DAISY_VAC_E_Front.hex` → `DAISY_VAC_E_Front_v1.0.0.hex`).
> **파일 내용과 SHA-256은 그대로입니다** — 재업로드가 아니라 이름만 바꿨습니다.
> 옛 이름으로 된 다운로드 주소는 더 이상 열리지 않습니다.

### 변경 사항

- 전원 투입 시 모든 출력이 잠시 ON되는 현상 수정 (2026.8.4)

### 빌드 정보

| 항목 | 값 |
|---|---|
| 소스 커밋 | `ebb8eea` (`main`) |
| 빌드 프리셋 | `Debug-Front` (FRONT) / `Debug-Back` (BACK) |
| 빌드 시각 | 2026-08-04 00:47:43 KST |
| 타깃 MCU | STM32F405RGT6 |
| EtherCAT ESC | LAN9252 |
| 툴체인 | GCC: (GNU Tools for STM32 14.3.rel1.20251027-0700) 14.3.1 20250623 |

### 산출물 (SHA-256)

| 파일 | 크기 | SHA-256 |
|---|---:|---|
| `DAISY_VAC_E_Front_v1.0.0.elf` | 1.5M | `3699df053f756f3ecb923ee69d0bba52bb1efd314f137e60e0bb2a0b4afb08ec` |
| `DAISY_VAC_E_Back_v1.0.0.elf` | 1.5M | `00bc485c37ed9b34dc608390e587bba30a9aeddc5a973b182f9b995a7885c611` |
| `DAISY_VAC_E_Front_v1.0.0.bin` | 42.0K | `23c4216592d58d8af07dc51d50a2a9a87e7b1bf03f31d262a3b12b866b827dde` |
| `DAISY_VAC_E_Back_v1.0.0.bin` | 42.5K | `38a7df020991e3625d9c7e23e1c97599b985f8bb019d8473fc22668d6b988df9` |
| `DAISY_VAC_E_Front_v1.0.0.hex` | 118.1K | `07d621d91b131cd208cd30787e036b1349032eb8248221248da28b5d503d26d1` |
| `DAISY_VAC_E_Back_v1.0.0.hex` | 119.5K | `ed0c3b05e15fee635fe95b6ed3faebd4f854801b539d7b6e86e1edb67ea36b87` |

### 플래시

```bash
# BACK 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Back_v1.0.0.hex -hardRst -rst --start
# FRONT 보드
STM32_Programmer_CLI --connect port=swd --download DAISY_VAC_E_Front_v1.0.0.hex -hardRst -rst --start
```

> FRONT/BACK 바이너리는 I/O 매핑이 다릅니다. 보드에 맞는 파일을 사용하세요.

</details>

<!-- RELEASES:END -->

## 라이선스 / 문의

배포된 바이너리는 지정된 하드웨어(`DAISY_VAC_E` FRONT/BACK 보드) 전용입니다.
문의는 [Issues](https://github.com/pjy4617/DAISY_VAC_E-firmware/issues)로 남겨주세요.
