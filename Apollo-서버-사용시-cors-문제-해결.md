로그인 재인증 기능인 restoreAcessToken 기능을 사용하기 위해서 쿠키를 사용해야 한다.
쿠키를 전송하기 위해서는 cors 정책 설정이 필요하다.
프론트와 백엔드에 각각 cors를 적용해주었지만 오류가 발생했다.

프론트에 적용한 cors 설정 코드
```javascript
const httpLink = new HttpLink({
    uri: 'http://localhost:3000/graphql',
    fetchOptions: {
        credentials: 'include',
        // credentials: 'same-origin'
    },
});
```
`include`를 적용하여 통신시 쿠키가 전송될 수 있도록 하였다.

<br>

백엔드에 적용한 cors 설정 코드
```javascript
app.enableCors({
        origin: "http://localhost:8080", // 요청을 보내는 클라이언트의 주소를 명시
        credentials: true,
    });
```

<br>

분명 프론트와 백엔드에 위와 같은 설정을 해주고 나면 쿠키 전송이 가능해야 하지만 cors 정책 위반 에러가 발생했다.

`Access to fetch at 'http://localhost:3000/graphql' from origin 'http://localhost:8080' has been blocked by CORS policy: The value of the 'Access-Control-Allow-Origin' header in the response must not be the wildcard '*' when the request's credentials mode is 'include'.`

백엔드 쪽에서 프론트에서 설정한 `include` 정책을 못 받아들이고 있었다. 분명 `credentials: true`로 설정했는데 이유로 알 수 없었다. 계속해서 문제가 뭔지 서칭해 보고 이것 저것 시도해본 다음 비로소 원인을 알 수 있었다. 바로 graphQL 통신시 사용하는 Apollo 서버의 문제였다.

<br>

확인 결과 Apollo 서버를 사용하는 경우에는 app.module에서 아래의 설정을 해주어야 한다.

```javascript
GraphQLModule.forRoot<ApolloDriverConfig>({
            cors: {
                origin: "http://localhost:8080", // 요청을 보내는 클라이언트의 주소를 명시
                credentials: true,
            },
        }),
```

통신시 사용하는 graphQL 모듈에 적용되는 설정이다. Apollo 서버를 사용하는 경우 Apollo 서버에서 자체적인 cors 정책을 가지고 있고 해당 정책이 graphQL 통신을 사용할 때는 더 우선한다고 한다. 따라서 위의 정책이 우선하여 적용된다. 안해주면 nestJS에서 cors 설정해줘도 graphQL 통신시 오류가 나게 된다.


<br>

위 문제로 몇일을 헤맸다. graphQL을 사용하면서 그냥 rest-api를 쓸 때보다 설정해줄 것도 많고 자료도 찾기 힘들어 프로젝트를 만드는데 배로 힘이 드는 것 같다. graphQL의 이점을 체감하기 위해 사용하고 있지만 처음의 러닝커브 때문에 생기는 힘듬은 어쩔 수 없는 것 같다.