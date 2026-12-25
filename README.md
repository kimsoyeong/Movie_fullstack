# Movie App

Node.js(Express) + React 풀스택 영화 웹앱입니다. TMDB API로 인기 영화 목록·상세·출연진을 보여주고, 회원가입/로그인과 즐겨찾기(Favorite) 기능을 제공합니다.

## 기술 스택

- **Client**: React 17 (Create React App), React Router v6, Redux(`react-redux`, `redux-thunk`, `redux-promise`), Ant Design 4, axios
- **Server**: Node.js, Express 4, MongoDB(mongoose), bcrypt, jsonwebtoken, cookie-parser
- **외부 API**: TMDB (`https://api.themoviedb.org/3/`, 이미지 `https://image.tmdb.org/t/p/`)

## 화면과 API

- `/` — 인기 영화 메인 이미지와 그리드 목록, 더 보기(`loadMoreItems`)
- `/movie/:movieId` — 영화 정보, 출연진 토글, 즐겨찾기 추가/제거
- `/favorite` — 내 즐겨찾기 목록 (로그인 필요)
- `/login`, `/register` — 로그인한 사용자는 진입 불가 (`Auth` HOC의 `option`으로 접근 제어)

서버 라우트 (`server/index.js`, 기본 포트 5000):

- `/api/users` — `GET /auth`, `POST /register`, `POST /login`, `GET /logout`
- `/api/favorite` — `POST /favoriteNumber`, `/favorited`, `/addToFavorite`, `/removeFromFavorite`, `/getFavoredMovie`

인증은 로그인 시 발급한 JWT를 `x_auth` 쿠키에 저장하고, `server/middleware/auth.js`에서 쿠키를 복호화·조회하는 방식입니다.

## 폴더 구조

```
Movie_fullstack/
├── client/                 # React 앱 (CRA)
│   └── src/
│       ├── components/     # App, Config, views/ (LandingPage, LoginPage, RegisterPage, MovieDetail.js, FavoritePage, NavBar, Footer)
│       ├── _actions/       # user_action, types
│       ├── _reducers/      # user_reducer
│       ├── hoc/auth.js     # 페이지 접근 제어 HOC
│       └── setupProxy.js   # /api → http://localhost:5000 프록시
└── server/
    ├── config/             # key.js (dev/prod 분기), prod.js
    ├── middleware/auth.js
    ├── models/             # User, Favorite
    ├── routes/             # users, favorite
    └── index.js
```

## 로컬 실행

1. MongoDB URI와 TMDB API 키를 설정합니다.
   - `server/config/dev.js` (gitignore 대상): `module.exports = { mongoURI: '...' }`
   - `client/src/components/Config.js`의 `API_KEY`에 TMDB API 키 입력
2. 의존성을 설치하고 루트에서 서버·클라이언트를 함께 실행합니다.

```bash
npm install
npm install --prefix client
npm run dev      # concurrently로 server(nodemon) + client(CRA) 실행
```

- 서버만: `npm run backend` (nodemon) 또는 `npm start` (`node server/index.js`)
- 클라이언트만: `npm run start --prefix client` (http://localhost:3000)
- 프로덕션 빌드: `npm run build --prefix client`

`client/src/setupProxy.js`가 `/api` 요청을 `http://localhost:5000`으로 프록시합니다.

## 참고

- `client/README.md`는 Create React App 기본 README가 그대로 남아 있습니다.
