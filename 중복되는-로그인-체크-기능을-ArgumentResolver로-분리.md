회원의 정보를 확인하거나 회원의 접근권한이 필요한 메소드에서 로그인을 했는지 확인해야하는 로직이 중복되는 문제가 발생했습니다.

<br>

이러한 불필요한 반복은 줄여야하고 분리해낼 수 있다면 가장 좋은 방법이 될 것입니다.

<br>

김영한님의 MVC1, MVC2 강의를 듣고 ArgumentResolver를 적용하면 분리해낼 수 있다는 것이 기억나 강의를 다시 듣고 검색을 통해 ArgumentResolver를 적용했습니다. 

<br>

## ArgumentResolver 란
- 정확히는, HandlerMethodArgumentResolver 라고 불립니다
- HandlerMethodArgumentResolver 는 스프링 3.1에서 추가된 Interface 입니다.

<br> 

주어진 요청을 처리할 때, 메서드 파라미터를 인자값들에 주입 해주는 전략 Interface 

즉 ArgumentResolver 에서 가공한 뒤 Controller 의 parameter 형식의 Annotation으로 넘겨주는 방식입니다

- ArgumentResolver를 Controller 단에서 사용하면 중복 코드 (HttpSession에서 세션 로드, HttpServletRequest에서 요청 url 및 ip 정보 로드 등)를 깔끔하게 처리할 수 있습니다 중복코드가 남아 있는 로그인 인증 처리 같은 경우에 많이 사용합니다.

<br>

회원을 관리하는 API를 만들게 되면 꼭 필요로 한 것이 인증처리 입니다.

매번 API에서 HttpServletRequest 를 parameter로 받아 get, set 하는 방식은 굉장히 번거롭고 많은 코드의 duplicate를 발생시킵니다.

이러한 중복 코드 문제를 해결하기 위한 방법이 HandlerMethodArgumentResolver를 이용한 것입니다.

<br>

## 구현 소스

### 1) WebConfig

```java
@RequiredArgsConstructor
@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final LoginUserArgumentResolver loginUserArgumentResolver;

    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> argumentResolvers) {
        argumentResolvers.add(loginUserArgumentResolver);
    }
}
```

<br>

### 2) @LoginUser
- 인증(로그인) 된 User interface 만들기
  - Annotation을 만들 때는 클래스 선언부에 @interface를 사용합니다 
- 이 interface는 향후 AOP 적용을 위해서 입니다.

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface LoginUser {
}

```

- @Target(ElementType.PARAMETER) : 파라미터에 해당 annotation을 사용할 수 있다
- @Retention(RetentionPolicy.RUNTIME) : 리플렉션 등을 활용할 수 있도록 런타임까지 정보가 남아있다.

<br>

### 3) LoginUserArgumentResolver
- HandlerInterceptorAdapter를 이용하여 사용자 정보를 인증합니다

```java
@RequiredArgsConstructor
@Component
public class LoginUserArgumentResolver implements HandlerMethodArgumentResolver {
    private final HttpSession httpSession;

    @Override
    public boolean supportsParameter(MethodParameter parameter) {

        boolean isLoginUserAnnotation = parameter.getParameterAnnotation(LoginUser.class) != null;
        boolean isUserClass = SessionUser.class.equals(parameter.getParameterType());

        return isLoginUserAnnotation && isUserClass;
    }

    @Override
    public Object resolveArgument(MethodParameter parameter, ModelAndViewContainer mavContainer, NativeWebRequest webRequest, WebDataBinderFactory binderFactory) throws Exception {

        HttpServletRequest request = (HttpServletRequest)
                webRequest.getNativeRequest();
        HttpSession session = request.getSession(false);
        if (session == null) {
            return null;
        }

        return httpSession.getAttribute("user");
    }
}
```

- resolverArgument() : 컨트롤러 호출 직전에 호출 되어서 세션에 있는 로그인 회원 정보인 user 객체를 찾아서 반환해준다

<br>

### 4) Controller에서 파라미터 적용

```java
@GetMapping("/")
    public String index(Model model, @LoginUser SessionUser user) {
        if (user != null) {
            model.addAttribute("userName", user.getName());
        }
        return "index";
    }
```

<br>

## 테스트
```java
    @Test
    @WithMockUser
    void ArgumentResolver_테스트() throws Exception {
        User user = User.builder()
                .name("이름")
                .email("aaa@gmail.com")
                .role(Role.USER)
                .address(new Address("서울", "은평구", "123-123"))
                .build();
        SessionUser loginUser = SessionUser.builder()
                .user(user)
                .build();

        mvc.perform(get("/")
                        .contentType(APPLICATION_JSON)
                        .sessionAttr("user", loginUser))
                .andExpect(status().isOk())
                .andDo(print());
    }

```

#### 인증(로그인) 성공 케이스  
<img width="427" alt="로그인성공" src="https://user-images.githubusercontent.com/103838236/225537901-0e83adb4-eead-47a9-be42-4470d11f5e46.png">

- 로그아웃 기능이 활성화 된다

<br>

#### 인증(로그인) 실패 케이스
<img width="611" alt="로그인x" src="https://user-images.githubusercontent.com/103838236/225537988-ea422480-2b52-4d0d-873f-51c7589e62b6.png">

- 로그인 기능이 활성화 된다




