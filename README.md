# Yoshi's woolly world Korean Patcher

Wii U 「요시 울리 월드」 **일본판**(`0005000010131F00`)을 한국어로 바꾸는 Aroma용 앱입니다. 비공식 팬 제작물이며 Nintendo와 관계가 없습니다. 게임 파일은 들어 있지 않으며, 설치된 게임이 있어야 합니다.

**[내려받기](../../releases)**

## 사용 방법
1. 릴리스의 `YoshiKoreanPatcher.wuhb`를 SD카드의 `wiiu/apps/`에 넣습니다.
2. Aroma에서 실행하고 「한글패치 적용」을 고릅니다.
3. 방법을 고른 뒤 GamePad 화면에서 끝까지 밀어 확인합니다.

| 방법 | 설명 |
|---|---|
| 영구 패치 | 설치된 게임 파일을 바꿉니다. 바꾸기 전 파일을 SD카드에 백업합니다. 디스크판은 할 수 없습니다. 끝나면 Wii U를 재시작합니다. |
| SDCafiine 패치 | SD카드에 한글 파일을 만들고 게임 파일은 그대로 둡니다. SDCafiine 플러그인이 필요합니다. |

- `sd:/wiiu/yoshi_kr_patcher/backup`은 되돌릴 때 필요하니 지우지 마세요.
- 다른 패치로 수정된 게임이면 본인이 덤프한 원본 파일을 `sd:/wiiu/yoshi_kr_patcher/original`에 넣어야 할 수 있습니다. 필요한 파일은 앱이 알려 줍니다.
- 전자 설명서는 아직 번역이 들어가지 않습니다.

## 크레딧
- 한글패치 · 패처 제작: NothingButAUser
- 인터페이스 원본: [Aroma Updater](https://github.com/wiiu-env/AromaUpdater) (Maschell, wiiu-env)
- 라이브러리: [libmocha](https://github.com/wiiu-env/libmocha), [libschrift](https://github.com/tomolt/libschrift) (Thomas Oltmann, ISC), [wut](https://github.com/devkitPro/wut), [zlib](https://zlib.net), [curl](https://curl.se), [Mbed TLS](https://github.com/Mbed-TLS/mbedtls)
- 게임 한글 글꼴: [Black Han Sans](https://github.com/zesstype/Black-Han-Sans) (Zess Type, SIL OFL 1.1)

이 저장소는 배포용이며, 릴리스는 소스 저장소에서 자동으로 복사됩니다.
