# MOTTA FM27 임대 주전 경쟁

Football Manager 27에서 **"이 선수를 이 팀에 임대 보내면 주전으로 뛸까?"**를 한 번에 보여 주는 BepInEx 모드입니다.

![임대 제의에서 연 주전 판정 창: 제의 받은 선수, 임대 조건, 그 자리 순위](docs/preview.png)

![임대 간 선수 탭: 약속한 출전과 지금 출전 비교](docs/preview-2.png)

- 다른 팀(구단) 화면에서 `Ctrl+Shift+L` → 우리 선수를 고르면 그 팀에서 설 자리와 **주전 유력 / 경쟁 / 벤치 위험** 판정을 보여 줍니다.
- 그 자리의 주전·벤치 선수와, 누구를 넘어야 하는지(또는 누구를 밀어내는지) 함께 보여 줍니다.
- **구단 비교** 탭: 다른 팀 화면에서 창을 열 때마다 그 구단의 판정이 쌓이고, 선수마다 본 구단을 좋은 순서로 보여 줍니다. 게임을 껐다 켜도 남고, 하나씩 또는 모두 지울 수 있습니다. 그 구단을 본 날의 결과라서 오래됐으면 그 팀 화면에서 다시 열어 주세요. 맡은 팀마다 30곳까지 남습니다.
- **임대 간 선수** 탭: 임대 보낸 우리 선수가 약속한 만큼 뛰는지 보여 줍니다.
- **게임 속 능력 판정**: 게임이 숨겨 둔 현재 능력(CA)으로 줄 세웁니다. 게임 AI 감독이 능력 높은 선수를 먼저 씁니다.
- 능력치를 숨기고 하는 커리어라면 설정에서 **능력 숫자 보기**를 끄면 CA 숫자와 막대 대신 순위와 말로만 보여 줍니다.
- 창은 끌어 옮길 수 있고, 설정에서 모드 끄기·켜기와 단축키 바꾸기를 할 수 있습니다.
- 게임 파일과 세이브를 바꾸지 않습니다. 새 판이 나오면 게임을 켤 때 저절로 받습니다.

## 받기

[최신 판 받기 (Releases)](https://github.com/wakoop/fm27-loan-fit-kr/releases/latest) — `MOTTA-FM27-LoanFit-v….zip`

## 설치

- **윈도우** (Steam, PC 게임패스): ZIP을 '모두 압축 풀기' → 게임을 끄고 `Install_FM27.cmd` 더블클릭. BepInEx 6 (IL2CPP)이 없으면 함께 설치합니다.
- **맥** (애플 실리콘, Steam·Epic): ZIP 안의 `맥에서 설치하기.txt`를 봐 주세요.

필요한 것: BepInEx 6 (IL2CPP) be.788 이상, **주전 판정과 구단 비교에는 게임의 인게임 에디터(유료 DLC)**. 에디터가 없으면 게임이 선수 능력(CA)을 알려 주지 않아 모든 선수가 '판정 보류'로 나옵니다('임대 간 선수' 탭은 CA를 쓰지 않습니다). 게임 언어는 한국어를 기준으로 시험했습니다.

## 설정

창의 설정 화면에서 모드 켜기, 능력 숫자 보기, 단축키를 바꿀 수 있습니다. 파일은 `BepInEx\config\local.fm27.loanfit.cfg` (게임을 끄고 메모장으로)

| 설정 | 기본 | 뜻 |
|---|---|---|
| Hotkey | Ctrl+Shift+L | 창 열기/닫기 (끄려면 Off) |
| Enabled | true | 모드 켜기 (false면 판정하지 않고 설정만 열림) |
| ShowNumbers | true | 능력 숫자 보기 (false면 CA 숫자·막대를 숨기고 순위와 말로만) |
| AutoUpdate | true | 새 판 자동으로 받기 |

## 문제가 생기면

스크린샷과 `BepInEx\LogOutput.log`를 [이슈](https://github.com/wakoop/fm27-loan-fit-kr/issues)에 올려 주세요.

## 지우기

게임을 끄고 `BepInEx\plugins\FM27LoanFit` 폴더를 지웁니다. 글꼴과 기록이 든 `BepInEx\FM27LoanFit` 폴더도 지워도 됩니다.

> ☕ 모드가 마음에 드셨다면 후원해 주세요: [크티](https://ctee.kr/place/motta) · [투네이션](https://toon.at/donate/motta) (후원하지 않아도 모든 기능은 무료입니다)

---
게임 값 읽기 코드의 출처와 라이선스, 창 글꼴(페이퍼로지, SIL OFL 1.1)은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)에 있습니다. Football Manager는 Sports Interactive의 상표이며, 이 모드는 공식 제품이 아닙니다.