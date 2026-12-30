<div align="center">

# 원신 기원·육성 도감

**원신 캐릭터의 복각 간격과 주간 보스 재료, 기원 기록을 한곳에서 찾아보세요.**

<sub>Genshin Wish Log: an unofficial, fan-made banner history and weekly boss material guide for Genshin Impact.<br/>비공식 팬 사이트입니다. HoYoverse가 만들거나 승인한 사이트가 아닙니다.</sub>

[사이트 열기](https://genshin-wish-log.vercel.app) &nbsp;|&nbsp; [주요 기능](#주요-기능) &nbsp;|&nbsp; [데이터 고치기](#데이터-고치기) &nbsp;|&nbsp; [개발](#개발) &nbsp;|&nbsp; [저작권](#저작권)

![HTML](https://img.shields.io/badge/HTML-CSS-e34f26?logo=html5&logoColor=fff)
![JavaScript](https://img.shields.io/badge/JavaScript-라이브러리_없음-f7df1e?logo=javascript&logoColor=000)
![Vercel](https://img.shields.io/badge/Vercel-배포-000?logo=vercel)

<img src="docs/preview.webp" alt="복각 화면. 가장 오래 복각이 없는 한정 5성과 버전별 목록이 보인다" width="900" />

</div>

스프레드시트로 정리하던 기원 기록을 웹사이트로 옮겼습니다.

## 주요 기능

- **복각**: 마지막 기원에서 지난 버전 수. 한정 5성, 4성, 묶음·귀환 기원으로 나눠 보고 오래된 순이나 최근 순으로 정렬
- **가장 오래 쉰 캐릭터**: 가장 오래 복각이 안 된 한정 5성과 다음 버전까지 남은 날짜를 첫 화면에 표시
- **사진으로 저장**: 복각 목록을 1열이나 2열 PNG로 저장
- **주보 재료**: 주간 보스마다 재료 3개와 그 재료를 쓰는 캐릭터. 캐릭터 이름, 보스 이름, 별명(시뇨라, 도토레 등)으로 검색
- **캐릭터**: 등급과 성별로 골라 보기, 등급별 성비 그래프
- **기원 기록**: 1.0부터 버전마다 전반과 후반에 나온 5성과 4성, 그때가 몇 번째 기원이었는지
- **캐릭터 창**: 캐릭터를 누르면 뜨는 창에 출시 버전, 지난 기원, 필요한 주보 재료 표시. 버전이나 보스를 누르면 그 기록으로 이동
- **휴대폰**: 화면을 옆으로 밀어 탭 이동
- **어두운 화면**: 기기 설정에 맞춰 자동 전환

## 데이터 고치기

기록은 모두 [`data.js`](data.js)에 있습니다. 이 파일만 고치면 복각 간격과 기원 횟수, 순위는 알아서 다시 계산됩니다.

### 새 버전이 나왔을 때

1. `DATES`에 새 버전의 시작일을 추가합니다.
2. `LOG` 맨 아래에 기원을 한 줄씩 추가합니다. 순서는 버전, 시기, 5성, 4성, 묶음·귀환입니다.
3. `NEXT`를 그다음 버전과 시작일로 바꿉니다.

```js
const NEXT = {"v": "7.4", "date": "2027.01.27"};

// LOG에 들어가는 한 줄
["7.3", "전반", ["아나스타샤", "다니카"], ["알료샤", "레일라", "설탕"], []],
```

> [!NOTE]
> 4성을 아직 모르면 `[]`로 비워 둡니다. 기원 기록에 "4성 미기록"으로 나옵니다.

묶음 기원이 있는 버전은 `PACK_LAND`에 나라 이름도 적습니다. 새 나라가 열려 8.x처럼 앞자리가 바뀌면 `index.html`의 `LANDS`에 나라 이름과 로고, 색을 추가합니다.

### 새 캐릭터가 나왔을 때

| 고칠 곳 | 넣을 내용 |
|---|---|
| `ROSTER` | 이름, 등급, 성별, 등장 버전대. 게임에 나온 순서대로 |
| `ICONS` | 이름을 맨 뒤에 추가. 이 순서(0부터)가 그림 파일 번호 |
| `chars/번호.webp` | 캐릭터 그림. 256×256, 투명 배경 |
| `CARDS`, `cards/번호.webp` | 명함이 있을 때만. 840×400 |
| `BOSSES` | 캐릭터가 쓰는 주보 재료 칸에 이름 추가 |
| `STANDARD` | 상시 5성일 때만 |
| `DEBUT` | 출시 버전이 첫 기원 버전과 다르거나 기원 기록이 없을 때만 |

> [!TIP]
> 이름은 모든 곳에 똑같이 적어야 합니다. 띄어쓰기가 다르면 다른 캐릭터로 셉니다. 그림이 아직 없으면 이름 첫 글자가 대신 나옵니다.

### 새 주간 보스가 나왔을 때

`BOSSES`, `BOSS_NAMES`, `BOSS_SHORT`, `BOSS_LAND`의 맨 뒤에 같은 순서로 추가하고, 그림을 아래 이름으로 넣습니다. 보스 번호는 0부터 셉니다.

| 그림 | 파일 | 크기 |
|---|---|---|
| 보스 | `bosses/번호.webp` | 512×512 |
| 바로가기 단추 | `bosses/번호s.webp` | 192×192 |
| 재료 3개 | `mats/(보스 번호×3+재료 순서).webp` | 144×144 |

별명으로도 검색되게 하려면 `BOSS_ALIAS`에 적습니다.

## 개발

정적 사이트라 설치나 빌드가 필요 없습니다. 저장소를 받아 서버만 띄우면 됩니다.

```bash
python3 -m http.server 8000   # http://localhost:8000
```

`main`에 올리면 Vercel이 [genshin-wish-log.vercel.app](https://genshin-wish-log.vercel.app)에 배포합니다. 그림과 글꼴의 캐시 시간은 `vercel.json`에서 정합니다.

> [!NOTE]
> `index.html`을 더블클릭해서 열어도 화면은 보이지만 사진으로 저장은 되지 않습니다. 저장까지 확인하려면 위처럼 서버를 띄워 주세요.

### 프로젝트 구조

```
index.html      화면, 스타일, 동작 전부
data.js         버전, 기원 기록, 캐릭터, 주간 보스
chars/          캐릭터 그림
cards/          캐릭터 창에 까는 명함, 먼저 띄우는 작은 그림(mini.js)
bosses/         주간 보스 그림
mats/           주보 재료 그림
nation/         나라 로고
fonts/          나눔스퀘어 네오 (사이트에 쓰는 글자만 담은 파일과 나머지)
sky.webp        보스 그림 뒤의 밤하늘
vercel.json     캐시 설정
```

## 저작권

원신 팬이 비상업 목적으로 만든 사이트이고, 광고와 유료 기능이 없습니다. 게임 이미지와 명칭의 권리는 COGNOSPHERE(HoYoverse)에 있습니다. 문제가 되는 자료가 있으면 [이슈](https://github.com/J-yerim/genshin-wish-log/issues)로 알려 주세요. 확인하고 내리겠습니다.

| 글꼴 | 쓰는 곳 | 라이선스 |
|---|---|---|
| [나눔스퀘어 네오](https://campaign.naver.com/nanumsquare_neo) | 본문 | SIL Open Font License |
| [함렛](https://github.com/hyper-type/hahmlet) | 제목과 큰 숫자 | SIL Open Font License 1.1 |
