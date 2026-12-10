# MOVIN Quest Companion APK

[English](README.md) | **한국어**

[![Latest release](https://img.shields.io/github/v/release/MOVIN3D/MOVIN-MetaQuest-APK?display_name=tag&label=latest)](https://github.com/MOVIN3D/MOVIN-MetaQuest-APK/releases/latest)

Meta Quest의 핸드 트래킹과 컨트롤러 입력을 같은 Wi-Fi에 있는 PC의 MOVIN Studio로 보내는 Quest 앱입니다. 스토어 앱이 아니라서 PC에서 USB로 한 번 설치해야 합니다.

**[⬇ MOVINQuestCompanion.apk 다운로드 (최신)](https://github.com/MOVIN3D/MOVIN-MetaQuest-APK/releases/latest/download/MOVINQuestCompanion.apk)** · [이전 버전](https://github.com/MOVIN3D/MOVIN-MetaQuest-APK/releases)

---

## 1. 설치

### 1) 준비물

- **헤드셋**: Quest 2 / 3 / 3S / Pro
- **데이터 전송용 USB-C 케이블** (충전 전용 케이블은 안 됨)
- **휴대폰의 Meta Horizon 앱** (Quest와 같은 Meta 계정으로 로그인)

### 2) 개발자 모드 켜기 (처음 한 번)

스토어에 없는 앱을 설치하려면 Quest의 개발자 모드가 필요합니다. 무료이고, 한 번 켜 두면 계속 유지됩니다.

1. PC 브라우저에서 [Meta Horizon 개발자 대시보드](https://developers.meta.com/horizon/manage/)에 Quest와 같은 Meta 계정으로 로그인합니다.
2. **팀(조직) 만들기**: 대시보드에서 새 팀을 만듭니다. 이름은 아무거나 괜찮습니다. 회사 팀이 이미 있으면 관리자에게 초대를 받아도 됩니다.
3. **계정 인증**: 대시보드의 인증(Verification) 메뉴에서 다음 중 하나로 인증합니다. 계정 소유자가 만 18세 이상이어야 합니다.
   - 휴대폰 번호 인증 (SMS 2단계 인증)
   - 결제 수단 등록 (PayPal 제외)
4. 휴대폰의 **Meta Horizon 앱**에서 다음 순서로 누릅니다.
   - 아래쪽 메뉴의 **헤드셋 아이콘**
   - 화면 위쪽의 **내 헤드셋**
   - `헤드셋 설정` (Headset Settings)
   - `개발자 모드` (Developer Mode) → **켜기**
5. Quest를 껐다가 다시 켭니다.

> 개발자 모드를 켤 수 없다고 나오면 2번(팀)과 3번(인증)이 끝났는지 확인해주세요. 자세한 내용은 [Meta 공식 안내](https://developers.meta.com/horizon/documentation/native/android/mobile-device-setup/)에 있습니다.

### 3) PC에 ADB 설치

설치용 PC는 Studio를 실행하는 PC와 달라도 됩니다.

**Windows** (PowerShell에서 실행)

```powershell
winget install --id=Google.PlatformTools -e
```

설치가 끝나면 PowerShell 창을 새로 열어야 `adb` 명령이 인식됩니다.

winget이 없으면 [Platform Tools](https://developer.android.com/tools/releases/platform-tools)를 받아 `C:\platform-tools`에 압축을 풀고, 이 폴더를 PATH에 추가합니다.

**Linux** (터미널에서 실행)

Ubuntu / Debian:

```bash
sudo apt install adb android-sdk-platform-tools-common
```

<details>
<summary>다른 배포판 (Fedora, Arch 등)</summary>

배포판에 맞는 명령 하나로 ADB를 설치합니다.

Fedora:

```bash
sudo dnf install android-tools
```

Arch:

```bash
sudo pacman -S android-tools
```

</details>

그다음 Quest에 USB로 접근할 수 있게 설정합니다. Ubuntu를 포함해 모든 배포판에서 실행합니다.

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="2833", MODE="0666", TAG+="uaccess"' \
  | sudo tee /etc/udev/rules.d/51-meta-quest.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### 4) Quest를 PC에 연결

1. USB-C 케이블로 Quest와 PC를 연결합니다.
2. Quest를 쓰면 USB 디버깅을 허용할지 묻는 창이 뜹니다. `이 컴퓨터에서 항상 허용`을 체크하고 `허용`을 누릅니다.
3. PC에서 확인합니다. Quest가 `device`로 표시되면 됩니다.

   ```bash
   adb devices
   ```

### 5) APK 설치

Windows는 PowerShell, Linux는 터미널을 열고 APK를 받은 폴더로 이동한 뒤 아래 명령을 실행합니다. 새 버전으로 업데이트할 때도 같은 명령을 쓰며, 설정은 그대로 유지됩니다.

```bash
adb install -r MOVINQuestCompanion.apk
```

---

## 2. 사용법

1. **PC (MOVIN Studio)**: `Capture` 탭의 `Tracking Options`에서 `Hand Tracking`을 켜고, `Source`를 `Quest`로 선택합니다. Studio 3.3.0부터는 컨트롤러를 들면 컨트롤러 입력을, 내려놓으면 핸드 트래킹을 자동으로 씁니다.
   - Studio 3.2.0 이하에서는 `Source` 대신 `Movin / Third-Party Glove`에서 `Quest`를 선택합니다.
2. **같은 Wi-Fi**: Quest와 PC를 같은 Wi-Fi에 연결합니다.
3. **앱 실행**: Quest의 `앱 라이브러리` → 오른쪽 위 드롭다운에서 `알 수 없는 출처` → `MOVINQuestCompanion`. 처음 실행할 때 핸드 트래킹 권한을 허용합니다.
4. **연결**: 앱이 같은 Wi-Fi의 MOVIN Studio를 찾아 자동으로 연결합니다.
   - 마지막으로 연결했던 PC가 검색되면 바로 연결합니다.
   - PC가 1대만 검색되면 2초쯤 뒤에 연결합니다.
   - PC가 여러 대 검색되면 목록에서 내 PC를 누릅니다. 목록에는 최대 3대까지 보이며, 내 PC가 없으면 IP를 입력합니다.
   - 목록이 계속 비어 있으면 숫자패드로 PC의 IP를 입력하고 `Connect`를 누릅니다.
   - 버튼을 누를 때는 광선을 버튼에 맞춘 뒤, 컨트롤러는 **트리거**를 누르고 맨손은 엄지와 검지 끝을 맞댑니다(**핀치**).
5. **연결 완료**: `● Connected`가 뜨면 패널이 사라지고 시야 아래쪽에 상태 한 줄만 남습니다. 앱은 항상 패스스루 화면으로 실행되므로 주변을 보면서 모션캡처를 할 수 있습니다 (Quest 2는 흑백).
6. **패널 다시 열기 / 닫기**
   - 컨트롤러: 왼쪽 컨트롤러의 메뉴(≡) 버튼
   - 맨손: 왼손 손바닥이 얼굴을 향하게 한 뒤 핀치 (오른손으로 하면 Quest 시스템 메뉴가 열립니다)
7. **연결 끊기, PC 바꾸기**: 패널을 열고 빨간 `Hold to disconnect or switch PC` 버튼에 광선을 맞춘 채, 트리거를 누르거나 핀치한 상태로 **1.5초** 유지합니다. 버튼 아래 막대가 다 차면 끊깁니다.
   - 끊은 뒤에는 자동으로 다시 연결하지 않으니 목록에서 PC를 직접 고르세요. 앱을 다시 실행하면 자동 연결이 돌아옵니다.

> 앱이 켜져 있는 동안에는 Quest 경계선(Guardian)이 표시되지 않습니다. 모션캡처 중 핸드 트래킹이 끊기지 않게 하기 위한 설정입니다.

자세한 Studio 사용법은 GitBook의 **MOVIN Studio 사용 가이드 → Hands → Quest**를 참고해주세요.

---

## 3. 문제 해결

### 설치

| 증상 | 해결 |
|---|---|
| `adb devices`에 아무것도 없음 | 데이터 전송용 케이블인지 확인, 다른 USB 포트 사용 |
| `unauthorized` | 케이블을 다시 꽂고 Quest에서 USB 디버깅 다시 허용 |
| (Windows) 장치 관리자에 노란 느낌표 | [Oculus ADB Driver](https://developers.meta.com/horizon/downloads/package/oculus-adb-drivers/) 설치 |
| (Linux) `no permissions` | [PC에 ADB 설치](#3-pc에-adb-설치)의 USB 접근 설정 명령 실행, `adb kill-server` 후 케이블 다시 연결 |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | `adb uninstall com.movin.questcompanion` 후 다시 설치 |
| `INSTALL_FAILED_INSUFFICIENT_STORAGE` | Quest 저장 공간 정리 |

### 연결

연결이 안 되면 Quest 화면에 노란 문구가 표시됩니다.

| 문구 / 증상 | 해결 |
|---|---|
| `⚠ PC found, no data reply` | Studio에서 `Hand Tracking`을 켜고 `Source`를 `Quest`로 선택했는지 확인, PC 방화벽에서 UDP 14044 허용 |
| `⚠ No reply from (IP)` | 표 아래 설명 참고 |
| `⚠ Can't reach PC` | 공용·게스트 Wi-Fi는 기기 간 통신을 막는 경우가 많음. 노트북이나 휴대폰 핫스팟에 두 기기를 연결 |
| `⚠ Different network` | Quest와 PC를 같은 Wi-Fi에 연결. 이미 같은 Wi-Fi라면 다른 곳에서 쓰던 IP가 저장돼 있을 수 있음. Studio가 `Capture` 탭에 있는지 확인한 뒤 빨간 버튼으로 끊고 목록에서 내 PC 선택 |
| `⚠ Connection lost` | PC 절전 여부, Studio가 `Capture` 탭에 있는지 확인 |
| `⚠ Network unavailable` | Quest의 Wi-Fi 연결 확인 |
| `⚠ IPv6-only Wi-Fi` | 일부 iPhone 핫스팟에서 발생. 노트북 핫스팟이나 공유기 사용 |
| PC 목록이 비어 있음 | Studio가 `Capture` 탭에 있는지 확인 (그때만 응답). 그래도 비어 있으면 IP를 직접 입력 |
| 다른 PC에 연결됨 | 빨간 버튼으로 끊고 목록에서 내 PC 선택. 다음부터는 그 PC를 기억 |

**`⚠ No reply from (IP)`**: 입력한 IP(또는 다른 곳에서 쓰던 IP)가 응답하지 않는데, 같은 Wi-Fi에서 다른 PC가 검색된 경우입니다.

- 검색된 PC가 내 PC라면: 빨간 버튼으로 끊고 목록에서 그 PC를 누릅니다.
- 내 PC가 아니라면: 내 PC의 Studio가 `Capture` 탭에 있는지 확인합니다.

방화벽에서 열어야 하는 포트는 UDP 14044(데이터)와 14045(자동 검색)입니다. Windows 보안 경고 창에서 `액세스 허용` 대신 `취소`를 누른 적이 있으면, `Windows Defender 방화벽을 통해 앱 또는 기능 허용`에서 MOVIN Studio를 다시 허용해주세요.

### 사용 중

| 증상 | 해결 |
|---|---|
| PC에 연결된 뒤 패널이 안 보임 | 정상. 메뉴 버튼이나 왼손 제스처로 열기 |
| `⚠ Hand tracking permission required` | Quest `설정`에서 핸드 트래킹을 켜고 앱 재실행 |
| 약 10초마다 손이 잠깐 멈췄다가 튐 | Quest `설정`의 Wi-Fi 화면이 열려 있을 때 발생. 창 닫기 |

---

## 4. 제거

```bash
adb uninstall com.movin.questcompanion
```
