<a id="readme-top"></a>

<div align="center">

# Okgil Edu Hub

**An embeddable education-info module for the Okgil area of Bucheon: school info, academic calendars, school meals and timetables from the NEIS Open API, plus a reading list and exam-week tools. Mount it into any web app, with or without React.**

[![Live](https://img.shields.io/badge/demo-live-brightgreen)](https://okgil-edu-hub.vercel.app)
![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Node](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)

**English** · [한국어](./README.ko.md)

[Open the demo](https://okgil-edu-hub.vercel.app)

</div>

---

## 🧩 Usage

```js
import { mountOkgilEduHub } from "@leadmaster/okgil-edu-hub";
import "@leadmaster/okgil-edu-hub/styles.css";

const hub = mountOkgilEduHub(document.getElementById("slot"), {
  officeCode: "J10",          // Gyeonggi office of education
  proxyUrl: "/api/neis",      // keeps your NEIS key on the server
  theme: "light",
  onEvent(e) { console.log(e.type); },
});
// hub.unmount();
```

With React, use `<OkgilEduHub {...options} />` (React 18+ is an optional peer dependency).

The NEIS fetchers (`fetchSchoolInfo`, `fetchSchedule`, `fetchMeals`, `fetchTimetable`) and data such as `OKGIL_SCHOOLS` and `READING_LOOP` are also exported. See [src/index.d.ts](./src/index.d.ts) for every option and event.

## 🚀 Run the demo

```bash
git clone https://github.com/Reasonofmoon/okgil-edu-hub.git
cd okgil-edu-hub
cp .env.example .env    # add your NEIS key
npm run demo            # → http://127.0.0.1:4177
```

The demo server serves the repo and proxies `/api/neis` to `open.neis.go.kr`. On Vercel, [api/neis.js](./api/neis.js) does the same.

## ⚙️ Environment variables

| Variable | Description |
|---|---|
| `NEIS_KEY` | NEIS Open API key (apply at open.neis.go.kr) |
| `OFFICE_CODE` | Office of education code, default `J10` |

`npm run collect` saves a snapshot of school, academy and schedule data to `data/neis/`.

> [!WARNING]
> `package.json` points `./core` types to `src/core/index.d.ts`, which does not exist yet.

<div align="center">

<a href="#readme-top">⬆ Back to top</a>

</div>
