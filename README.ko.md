<a id="readme-top"></a>

<div align="center">

# 옥길 교육정보 허브

**부천 옥길 지역의 학교 정보, 학사일정, 급식, 시간표를 NEIS 오픈 API로 가져오고 추천 도서와 시험 기간 도구를 더한 임베드용 모듈입니다. React가 있든 없든 어떤 웹앱에도 붙일 수 있습니다.**

[![Live](https://img.shields.io/badge/demo-live-brightgreen)](https://okgil-edu-hub.vercel.app)
![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Node](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)

[English](./README.md) · **한국어**

[데모 열기](https://okgil-edu-hub.vercel.app)

</div>

---

## 🧩 사용법

```js
import { mountOkgilEduHub } from "@leadmaster/okgil-edu-hub";
import "@leadmaster/okgil-edu-hub/styles.css";

const hub = mountOkgilEduHub(document.getElementById("slot"), {
  officeCode: "J10",          // 경기도교육청
  proxyUrl: "/api/neis",      // NEIS 키를 서버에만 둔다
  theme: "light",
  onEvent(e) { console.log(e.type); },
});
// hub.unmount();
```

React에서는 `<OkgilEduHub {...options} />`를 씁니다 (React 18 이상, 선택 peer dependency).

NEIS 조회 함수(`fetchSchoolInfo`, `fetchSchedule`, `fetchMeals`, `fetchTimetable`)와 `OKGIL_SCHOOLS`, `READING_LOOP` 같은 데이터도 export됩니다. 전체 옵션과 이벤트는 [src/index.d.ts](./src/index.d.ts)를 보세요.

## 🚀 데모 실행

```bash
git clone https://github.com/Reasonofmoon/okgil-edu-hub.git
cd okgil-edu-hub
cp .env.example .env    # NEIS 키 입력
npm run demo            # → http://127.0.0.1:4177
```

데모 서버는 저장소 파일을 서빙하고 `/api/neis` 요청을 `open.neis.go.kr`로 넘깁니다. Vercel에서는 [api/neis.js](./api/neis.js)가 같은 일을 합니다.

## ⚙️ 환경 변수

| 변수 | 설명 |
|---|---|
| `NEIS_KEY` | NEIS 오픈 API 인증키 (open.neis.go.kr에서 신청) |
| `OFFICE_CODE` | 교육청 코드, 기본값 `J10` |

`npm run collect`를 실행하면 학교·학원·학사일정 데이터 스냅샷을 `data/neis/`에 저장합니다.

> [!WARNING]
> `package.json`의 `./core` 타입 경로가 `src/core/index.d.ts`를 가리키지만 이 파일은 아직 없습니다.

<div align="center">

<a href="#readme-top">⬆ 맨 위로</a>

</div>
