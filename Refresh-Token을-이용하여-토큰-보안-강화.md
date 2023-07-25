JWT를 이용한 토큰 인증 방법은 토큰을 해킹 당하면 위험하다. 이를 위해 토큰의 유효기간을 짧게 설정하면 사용자가 유효기간이 다 됐을 때마다 다시 로그인해야 하므로 불편해진다. 이 문제를 해결하기 위해 로그인 요청을 하고 나서, 서버에서 토큰을 프론트에게 넘겨줄 때, 토큰을 하나 더 만들어서 넘겨주었다. 이 토큰이 `Refresh Token`이다. `Refresh Token`은 `Access Token`보다 긴 유효시간을 가지면서 서버에 요청하여 자동으로 `Access Token`을 발급받기 위해 쓰인다. `Refresh Token` 또한 탈취 가능성이 있기 때문에 유효시간을 너무 길게 설정하면 안된다. 이 프로젝트에서는 `Access Token`은 1시간 `Refresh Token`은 24시간으로 설정하였다.

### 코드
```javascript
// 로그인 코드
async login({ email, password, context }: IAuthServiceLogin): Promise<object> {
        const user = await this.userService.findOneByEmail({ email });

        if (!user) throw new UnprocessableEntityException("이메일이 없습니다.");

        const isAuth = await bcrypt.compare(password, user.password);
        if (!isAuth) throw new UnprocessableEntityException("암호가 틀렸습니다.");

        this.setRefreshToken({ user, res: context.res });

        const token = this.getAccessToken({ user });

        return { token: token, userId: user.userId };
    }
```
위 처럼 로그인시 `setRefreshToken`를 호출하여 `Refresh Token`을 발급받아 저장한다.

```javascript
// Refresh Token 발급 코드
setRefreshToken({ user, res }: IAuthServiceSetRefreshToken): void {
        const refreshToken = this.jwtService.sign({ email: user.email, sub: user.userId }, { secret: process.env.JWT_REFRESH_KEY, expiresIn: "2w" });

        res.setHeader("Set-Cookie", `refreshToken=${refreshToken}; path=/;`);
    }
```
위 코드를 보면 쿠키에 `Refresh Token`을 쿠키에 저장한다. 프론트에서는 `Access Token`이 만료될 때마다 쿠키에 저장된 `Refresh Token`으로 토큰 재발급을 시도한다.


```javascript
// 프론트 로그인 코드
loginAndCheck(obj) {
            this.signIn(obj)
                .then((res) => {
                    if (res === "success") {
                        this.$refs.logInModal.setAttribute("data-bs-dismiss", "modal"); // "$refs" -> vue에서 제공하는 요소 접근 기능
                        this.$refs.logInModal.click();

                        if (this.token) {
                            // 1시간 후에 시작하여 1시간마다 restoreToken 함수를 실행
                            setTimeout(() => {
                                setInterval(() => {
                                    this.restoreToken()
                                        .then((res) => {
                                            if (res === "success") console.log("토큰이 재발행됨.");
                                        })
                                        .catch((error) => {
                                            console.log(error.message);
                                        });
                                }, 3600000); // 3600000ms = 1시간
                            }, 3600000);
                        }
                    }
                })
                .catch((error) => {
                    alert(error.message);
                });
        },
```
프론트에서는 로그인과 동시에 시간을 카운트해 1시간마다 토큰을 재발급 받는다.

