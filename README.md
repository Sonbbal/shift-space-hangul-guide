# Shift + Space 한영전환 설정 완벽 가이드

> macOS와 Windows 모두에서 **Shift + Space**로 한영전환을 통일하는 방법입니다. 카라비너(Karabiner) 같은 서드파티 앱 없이, **시스템 자체 설정만으로** 해결합니다.

---

## 목차

1. [Windows 설정 (간단)](#1-windows-설정)
2. [macOS 설정 (plist 수정)](#2-macos-설정)
3. [macOS 설정이 풀렸을 때 복구하기](#3-macos-설정이-풀렸을-때-복구하기)
4. [트러블슈팅 (문제 해결)](#4-트러블슈팅)

---

## 1. Windows 설정

Windows는 **키보드 레이아웃을 "종류 3"으로 변경**하면 끝입니다. 별도 프로그램이 필요 없고, OS 업데이트에도 유지됩니다.

### Windows 11

1. **Win + I** 키를 눌러 **설정**을 엽니다.

2. 왼쪽 메뉴에서 **시간 및 언어**를 클릭합니다.

3. **언어 및 지역**을 클릭합니다.

4. "기본 설정 언어" 목록에서 **한국어** 항목을 찾습니다.

5. 한국어 오른쪽의 **⋯ (점 세 개)** 버튼을 클릭합니다.

6. **언어 옵션**을 선택합니다.

7. 아래로 스크롤하여 **키보드** 섹션을 찾습니다.

8. **레이아웃 변경** 버튼을 클릭합니다.

9. 드롭다운 메뉴에서 **한글 키보드(101키) 종류 3**을 선택합니다.

    > 종류 3은 한/영 전환 = `Shift + Space`, 한자 변환 = `Ctrl + Space` 입니다.

10. **지금 다시 시작** 버튼을 클릭하여 PC를 재부팅합니다.

11. 재부팅 후 아무 텍스트 입력 창에서 `Shift + Space`를 눌러 한영전환이 되는지 확인합니다.

### Windows 10

1. **Win + I** 키를 눌러 **설정**을 엽니다.

2. **시간 및 언어**를 클릭합니다.

3. 왼쪽 메뉴에서 **언어**를 클릭합니다.

4. "기본 설정 언어" 목록에서 **한국어**를 클릭하면 **옵션** 버튼이 나타납니다.

5. **옵션** 버튼을 클릭합니다.

6. **하드웨어 키보드 레이아웃** 항목에서 **레이아웃 변경** 버튼을 클릭합니다.

7. **한글 키보드(101키) 종류 3**을 선택합니다.

8. **지금 다시 시작**을 클릭하여 재부팅합니다.

### 종류 3 변경 시 참고사항

- 종류 3으로 바꾸면 **기존 한/영 키(오른쪽 Alt)로는 한영전환이 안 됩니다.**
- 본인만 쓰는 PC라면 상관없지만, 다른 사람과 공유하는 PC라면 참고하세요.
- 한/영 키와 Shift+Space를 **둘 다 쓰고 싶다면** 레지스트리 수정이 필요합니다 (아래 트러블슈팅 참고).

---

## 2. macOS 설정

macOS는 시스템 설정 UI에서 Shift+Space를 직접 입력할 수 없는 경우가 많아서, **터미널에서 시스템 단축키 설정 파일(plist)을 직접 수정**합니다.

서드파티 앱이 전혀 필요 없고, macOS 시스템 자체의 단축키 설정을 바꾸는 것이라 백그라운드 프로그램 없이 동작합니다.

### 사전 확인: 입력 소스에 한국어와 영어가 모두 있는지 확인

1. **시스템 설정** → **키보드** → **텍스트 입력** → **입력 소스** → **편집**

2. 목록에 **한국어**(예: 2벌식)와 **영어**(예: ABC 또는 US)가 모두 있어야 합니다.

3. 없다면 **+** 버튼을 눌러 추가하세요.

### 설정 방법 (터미널 명령어)

#### Step 1: 터미널 열기

- **Spotlight** (Cmd + Space) → "터미널" 입력 → Enter
- 또는 **Finder** → 응용 프로그램 → 유틸리티 → 터미널

#### Step 2: 현재 설정 백업

만약을 위해 원본 파일을 백업해둡니다. 아래 명령어를 터미널에 **복사 → 붙여넣기 → Enter**:

```bash
cp ~/Library/Preferences/com.apple.symbolichotkeys.plist ~/Library/Preferences/com.apple.symbolichotkeys.plist.backup
```

> 나중에 원래대로 되돌리고 싶으면 backup 파일을 다시 복사하면 됩니다.

#### Step 3: "입력 메뉴에서 다음 소스 선택" (61번)을 Shift+Space로 설정

아래 명령어를 **한 줄 전체를** 복사해서 붙여넣고 Enter:

```bash
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 61 '<dict><key>enabled</key><true/><key>value</key><dict><key>type</key><string>standard</string><key>parameters</key><array><integer>32</integer><integer>49</integer><integer>131072</integer></array></dict></dict>'
```

> 숫자의 의미:
>
> - `32` = Space의 ASCII 코드
> - `49` = Space 키의 가상 키코드
> - `131072` = Shift 키 (modifier 값)

#### Step 4: "이전 입력 소스 선택" (60번) 충돌 방지 설정

60번을 비워두면 61번이 작동하지 않으므로, 쓰지 않는 키 조합을 넣어둡니다.

```bash
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 60 '<dict><key>enabled</key><true/><key>value</key><dict><key>type</key><string>standard</string><key>parameters</key><array><integer>32</integer><integer>49</integer><integer>393216</integer></array></dict></dict>'
```

> `393216` = Ctrl(262144) + Shift(131072) 즉, 60번에는 Ctrl+Shift+Space가 할당됩니다. (실제로 쓸 일 없음)

#### Step 5: 설정 즉시 적용

재부팅 없이 바로 적용하는 명령어입니다:

```bash
/System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u
```

> 이 명령어를 실행해도 바로 안 먹히는 경우가 있습니다. 그럴 때는 **로그아웃 → 재로그인** 또는 **재부팅**하세요.

#### Step 6: 재부팅 시 주의사항

재부팅할 때 **"다시 로그인하면 윈도우 다시 열기" 체크박스를 해제**한 상태에서 재시동하세요. 이 옵션이 켜져 있으면 수정한 값이 원래대로 되돌아갈 수 있습니다.

#### Step 7: 설정 확인

재부팅 후 아래 경로로 가서 확인합니다:

1. **시스템 설정** → **키보드** → **키보드 단축키...** 클릭
2. 왼쪽에서 **입력 소스** 선택
3. **"입력 메뉴에서 다음 소스 선택"** 항목이 **⇧Space**로 표시되면 성공!

아무 앱에서 텍스트 입력 중 `Shift + Space`를 눌러 한영전환이 되는지 확인하세요.

### 왜 61번(다음 소스 선택)을 쓰는가?

- **60번(이전 입력 소스 선택)**: Shift+Space를 여기에 할당하면 전환 시 딜레이가 생기는 경우가 있음
- **61번(입력 메뉴에서 다음 소스 선택)**: 키를 누르는 순간 바로 전환되어 훨씬 빠르고 안정적
- macOS Tahoe(26)에서는 60번 사용 시 외장 키보드에서 입력 소스가 되돌아가는 버그도 보고됨

---

## 3. macOS 설정이 풀렸을 때 복구하기

macOS 메이저 업데이트(예: 26.2 → 27.0) 후 드물게 설정이 초기화될 수 있습니다. 이럴 때를 대비해 **복구 스크립트**를 만들어두면 편합니다.

### 복구 스크립트 만들기

#### 1. 터미널에서 스크립트 파일 생성

```bash
cat > ~/fix-shift-space.sh << 'EOF'
#!/bin/bash
# Shift+Space 한영전환 복구 스크립트

# 61번: "입력 메뉴에서 다음 소스 선택" → Shift+Space
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 61 '<dict><key>enabled</key><true/><key>value</key><dict><key>type</key><string>standard</string><key>parameters</key><array><integer>32</integer><integer>49</integer><integer>131072</integer></array></dict></dict>'

# 60번: "이전 입력 소스 선택" → Ctrl+Shift+Space (충돌 방지용)
defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 60 '<dict><key>enabled</key><true/><key>value</key><dict><key>type</key><string>standard</string><key>parameters</key><array><integer>32</integer><integer>49</integer><integer>393216</integer></array></dict></dict>'

# 설정 즉시 적용
/System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u

echo ""
echo "Shift+Space 한영전환 설정 완료!"
echo "   적용이 안 되면 로그아웃 후 재로그인 하세요."
echo ""
EOF
```

#### 2. 실행 권한 부여

```bash
chmod +x ~/fix-shift-space.sh
```

#### 3. 설정이 풀렸을 때 사용법

터미널을 열고 아래 한 줄만 입력하면 됩니다:

```bash
~/fix-shift-space.sh
```

---

## 4. 트러블슈팅

### macOS: plist 수정 후에도 안 되는 경우

**증상**: 명령어를 실행했는데 Shift+Space가 작동하지 않음

**해결 순서**:

1. **로그아웃 → 재로그인** 또는 **재부팅** 해보세요. (activateSettings가 안 먹히는 경우)

2. 재부팅할 때 **"다시 로그인하면 윈도우 다시 열기" 체크 해제** 확인

3. **시스템 설정 → 키보드 → 키보드 단축키 → 입력 소스**에서 "입력 메뉴에서 다음 소스 선택" 항목이 **체크(활성화)** 되어 있는지 확인. 체크가 안 되어 있으면 체크하세요.

4. 그래도 안 되면 **plist 파일을 직접 확인**:

    ```bash
    defaults read com.apple.symbolichotkeys AppleSymbolicHotKeys | grep -A 10 '"61"'
    ```

    출력에서 `parameters` 배열이 `(32, 49, 131072)`인지 확인하세요.

5. 값이 이상하면 **백업에서 복원 후 다시 시도**:

    ```bash
    cp ~/Library/Preferences/com.apple.symbolichotkeys.plist.backup ~/Library/Preferences/com.apple.symbolichotkeys.plist
    ```

    그리고 Step 3부터 다시 진행.

### macOS: Caps Lock 한영전환과 충돌하는 경우

**증상**: Shift+Space와 Caps Lock 한영전환이 동시에 작동하여 혼란

**해결**: 시스템 설정 → 키보드 → 입력 소스 → 편집 → **"한/A 키로 ABC 입력 소스 전환"** 옵션을 **끄세요**.

### macOS: 특정 앱에서만 안 되는 경우

일부 앱(특히 JetBrains IDE, 게임 등)은 Shift+Space를 자체 단축키로 사용합니다. 해당 앱의 키보드 단축키 설정에서 Shift+Space 바인딩을 제거하거나 변경하세요.

### Windows: 종류 3 변경 후 한/영 키도 같이 쓰고 싶은 경우

종류 3에서는 기본적으로 한/영 키(오른쪽 Alt)가 비활성화됩니다. 둘 다 쓰려면 레지스트리 수정이 필요합니다:

1. `Win + R` → `regedit` 입력 → Enter
2. 아래 경로로 이동:

    ```
    HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\i8042prt\Parameters
    ```

3. `OverrideKeyboardType` 값을 확인 (종류 3이면 `8`)
4. 한/영 키도 함께 사용하려면 별도의 키 리매핑이 필요하므로, **jwShiftSpaceKey** (무료, badayak.com) 프로그램 사용을 권장합니다. 이 프로그램은 종류 1(기본)을 유지하면서 Shift+Space를 추가하는 방식입니다.

### Windows: 종류 3으로 바꿨는데 안 되는 경우

1. **반드시 재부팅** 해야 적용됩니다. (로그아웃만으로는 부족)
2. 재부팅 후에도 안 되면 **설정 → 시간 및 언어 → 언어 및 지역**에서 한국어 항목의 언어 옵션을 다시 열어 종류 3이 제대로 선택되어 있는지 확인하세요.

---

## 부록: Modifier 키 코드 참조표 (macOS plist용)

| Modifier 키 | 코드 값 |
|---|---|
| Shift | 131072 |
| Control | 262144 |
| Option | 524288 |
| Command | 1048576 |
| Ctrl + Shift | 393216 |
| Cmd + Shift | 1179648 |
| Cmd + Option | 1572864 |

조합하려면 해당 값을 더하면 됩니다. 예: Command + Space로 한영전환 → 131072 대신 1048576을 사용

---

> 마지막 업데이트: 2026년 2월 | 적용 확인 OS: macOS Tahoe 26.2 / Windows 11 24H2
