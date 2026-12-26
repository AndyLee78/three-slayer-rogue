# SFX Credits & License

## 직접 합성 (2026-12-25)
`tap` `march` `recruit` `forge` `relic` `alarm` — `scripts/gen-ui-sfx.py`로 계산해 만들었다. 외부 음원을 쓰지 않아 표기 의무가 없다.

## Kenney (www.kenney.nl) — CC0 1.0
아래 표의 파일. Impact Sounds 1.0, RPG Audio, Interface Sounds 팩에서 이름만 바꿔 가져왔다(가공 없음).
저작권 표기 의무는 없다. 받은 날짜: 2026-12-02.

| 게임 파일 | 원본 파일 |
|---|---|
| `card.ogg` | `bookPlace1.ogg` |
| `card_2.ogg` | `bookPlace2.ogg` |
| `card_3.ogg` | `bookPlace3.ogg` |
| `hitLight.ogg` | `knifeSlice.ogg` |
| `hitLight_2.ogg` | `knifeSlice2.ogg` |
| `hitLight_3.ogg` | `chop.ogg` |
| `hitHeavy.ogg` | `impactMetal_heavy_000.ogg` |
| `hitHeavy_2.ogg` | `impactMetal_heavy_001.ogg` |
| `hitHeavy_3.ogg` | `impactMetal_heavy_002.ogg` |
| `hitHeavy~body.ogg` | `impactPunch_heavy_000.ogg` |
| `hitHeavy~body_2.ogg` | `impactPunch_heavy_001.ogg` |
| `thrust.ogg` | `drawKnife1.ogg` |
| `thrust_2.ogg` | `drawKnife2.ogg` |
| `thrust_3.ogg` | `drawKnife3.ogg` |
| `block.ogg` | `impactWood_medium_000.ogg` |
| `block_2.ogg` | `impactWood_medium_001.ogg` |
| `block~ring.ogg` | `impactMetal_medium_000.ogg` |
| `block~ring_2.ogg` | `impactMetal_medium_001.ogg` |
| `guardBreak.ogg` | `impactPlank_medium_000.ogg` |
| `guardBreak_2.ogg` | `impactPlank_medium_001.ogg` |
| `coin.ogg` | `handleCoins.ogg` |
| `coin_2.ogg` | `handleCoins2.ogg` |
| `status.ogg` | `cloth1.ogg` |
| `status_2.ogg` | `cloth2.ogg` |
| `defeat.ogg` | `impactSoft_heavy_000.ogg` |
| `defeat_2.ogg` | `impactSoft_heavy_001.ogg` |
| `defeat_3.ogg` | `impactSoft_heavy_002.ogg` |
| `defeat~drop.ogg` | `dropLeather.ogg` |
| `skill.ogg` | `impactBell_heavy_000.ogg` |
| `skill_2.ogg` | `impactBell_heavy_001.ogg` |

## Freesound (freesound.org) — CC0 1.0
화살·불·북·궁극기·승패 10개 파일. 각 소리의 미리듣기 음원(MP3)을 받아 자르고, 일부는 섞어 OGG로 다시 만들었다.
모두 CC0라 저작권 표기 의무는 없다. 받은 날짜: 2026-12-02.

| 게임 파일 | 원본 제목 | 작성자 | 주소 | 가공 |
|---|---|---|---|---|
| `arrow.ogg` | FX_bow&arrow.wav | Lydmakeren | https://freesound.org/s/511490/ | 앞 0.08초 잘라냄 |
| `arrow_2.ogg` | Arrow  Loose.wav | saturdaysoundguy | https://freesound.org/s/394185/ | 앞 0.03초 잘라냄 |
| `arrow_3.ogg` | Arrow Release and Hit.wav | calvarychurchatlanta | https://freesound.org/s/179996/ | 0.2~0.8초 구간 |
| `fire.ogg` | Short-Fireball-Woosh.flac | wjl | https://freesound.org/s/267887/ | 0.95초로 줄임 |
| `fire_2.ogg` | Fire Magic | qubodup | https://freesound.org/s/442872/ | 0.8초로 줄임 |
| `turn.ogg` | JH Big Tom 2 (F 1.5 sec).wav | Johnnie_Holiday | https://freesound.org/s/687924/ | 1.0초로 줄임 |
| `turn_2.ogg` | Drum Hit 3.wav | robertmcdonald | https://freesound.org/s/139507/ | 0.49초부터 1.0초 |
| `ultimate.ogg` | timpaniroll01.wav | Erratic | https://freesound.org/s/233/ | 0.2초부터 0.87초, 점점 크게 |
| `ultimate.ogg` | gong.WAV | BOSS MUSIC | https://freesound.org/s/121800/ | 0.85초 지점에 겹침 |
| `ultimate.ogg` | JH Big Tom 2 (F 1.5 sec).wav | Johnnie_Holiday | https://freesound.org/s/687924/ | 0.85초 지점에 겹침 |
| `victory.ogg` | JH Big Tom 2 (F 1.5 sec).wav | Johnnie_Holiday | https://freesound.org/s/687924/ | 0초·0.40초 |
| `victory.ogg` | JH Big Tom 1 (C 2 sec).wav | Johnnie_Holiday | https://freesound.org/s/687925/ | 0.22초·0.60초 |
| `victory.ogg` | BULGARIAN GONG.wav | zgump | https://freesound.org/s/82523/ | 0.60초 지점에 겹침 |
| `lose.ogg` | war horn.wav | adharca | https://freesound.org/s/539956/ | 0.1초부터 2.3초 |

만드는 스크립트는 저장소에 없다(임시 폴더에서 작업). 다시 만들려면 위 주소의 소리를 받아 표의 구간대로 자른다.
교체 전 합성음은 `art-src/sfx-synth-pack/`에 보관한다(게임에는 쓰이지 않는다).
