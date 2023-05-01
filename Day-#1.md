### 웹 프로젝트 만들기

[NextJS Getting Started](https://nextjs.org/docs)를 참고하여 아래와 같이 웹 프로젝트를 생성한다.

```shell
$ npx create-next-app@latest --typescript
Need to install the following packages:
  create-next-app@13.3.4
Ok to proceed? (y) y
✔ What is your project named? … vdiary
✔ Would you like to use ESLint with this project? … No / Yes
✔ Would you like to use Tailwind CSS with this project? … No / Yes
✔ Would you like to use `src/` directory with this project? … No / Yes
✔ Would you like to use experimental `app/` directory with this project? … No / Yes
✔ What import alias would you like configured? … @/*
Creating a new Next.js app in /path/to/vdiary.

Using npm.

Initializing project with template: default-tw


Installing dependencies:
- react
- react-dom
- next
- typescript
- @types/react
- @types/node
- @types/react-dom
- tailwindcss
- postcss
- autoprefixer
- eslint
- eslint-config-next


added 326 packages, and audited 327 packages in 18s

116 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
Initialized a git repository.
```

### Firebase 프로젝트 만들기

[Firebase Console](https://console.firebase.google.com)에서 `vdiary-web` 프로젝트를 생성한다.

생성한 프로젝트 링크는 [Firebase vdiary-web](https://console.firebase.google.com/project/vdiary-web/overview)이다.

차후 Firebase Hosting을 위해 아래와 같이 도구를 설치한다.

```shell
$ npm install -g firebase-tools
```

`firebase init` 명령을 통해 초기화를 진행해야 하나, NextJS 빌드 등의 학습 선행이 필요하므로 다음에 진행하도록 한다.



