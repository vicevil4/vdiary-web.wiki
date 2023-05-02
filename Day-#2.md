### 빌드설정

[Static HTML export](https://nextjs.org/docs/advanced-features/static-html-export)를 참고하여

빌드 시 `next.config.js` 설정을 아래와 같이 추가한다.

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  output: 'export',
  distDir: 'dist',

  // https://nextjs.org/docs/api-reference/next.config.js/trailing-slash
  // Next.js에서는 기본적으로 url 뒤에 '/' 가 붙는 것을 없는 것으로 바꾸어 이동한다.
  // '/about/' -> '/about' 으로 처리하여 이동한다는 뜻이며,
  // 아래와 같이 옵션을 지정하면 이를 반대로 처리하게 된다.
  // '/about' -> '/about/' 으로 처리하게 된다.
  trailingSlash: true,  
}

module.exports = nextConfig
```

수정 후 아래 명령으로 빌드하면 

> npm run build

`./dist` 폴더에 `Static HTML` 결과가 생성된다.

Firebase Hosting에는 해당 결과물을 배포해보면 될 것 같다.

