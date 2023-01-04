## 같은 URL, 다른 HTTP method 일 때, 인터셉터를 어떻게 적용할 수 있을까?

## 0) 개요

1) POST : /books/1 (책 등록 기능, 로그인 필요함)
2) GET : /books/1 (책 조회 기능, 로그인 필요 없음)
- 위와 같은 URL이 있다고 해보자.

## 1) HttpServletRequest.getMethod() 이용하기

- 인터셉터는 URL에 대해서만 적용할 수 있다.
- URL이 같기 때문에 인터셉터를 적용하려면 각각의 인터셉터가 필요하다.

```
@Override
    public boolean preHandle(final HttpServletRequest request, final HttpServletResponse response, final Object handler) throws Exception {
        if (!HttpMethod.POST.matches(request.getMethod())) {
            return true;
        } ...

        if (!HttpMethod.GET.matches(request.getMethod())) {
            return true;
        } ...

```
- request.getMethod()를 이용하면 위와 같이 해결해야 하는데, 결국 각 HTTP method마다 설정할 수 밖에 없어진다.

## 2) Annotation 이용하기

```
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LoginRequired {
}
```
- 메서드에 붙을 Annotation을 만들어 주자.

```
public class LoginInterceptor implements HandlerInterceptor {

    ...
    @Override
    public boolean preHandle(ttpServletRequest request, ttpServletResponse response, bject handler)
            throws Exception {
```
```
        if (!(handler instanceof HandlerMethod)) {
            return true;
        }
        HandlerMethod handlerMethod = (HandlerMethod) handler; // (1)
```
- hanlder가 HandlerMethod의 타입과 일치하는지 확인한다.
- 타입이 일치하지 않는다면 HandlerMethod의 기능을 사용하기 위해 Object 타입으로 들어온 hanlder를 HandlerMethod 타입으로 형변환 한다.
```
        LoginRequired loginRequired = handlerMethod.getMethodAnnotation(LoginRequired.class); // (2)
        if (Objects.isNull(loginRequired)) {
            return true; // (3)
        }
```
- 대상이 되는 메서드가 @LoginRequired 어노테이션이 붙어있는 메서드가 아니라면 getMethodAnnotation으로 꺼낼 값이 없으므로 loginRequired값은 null이 된다.
- loginRequired 값이 null이 나오면 인터셉터가 처리할 메서드가 아니므로 true를 반환해 인터셉터를 멈춘다.
```
        ... // (4) (인터셉터의 로직 처리)
    }
    ...
}
```
- 그 다음부터는 @LoginRequired가 붙어있는 메서드를 처리할 인터셉터의 로직을 작성하면 된다.

출처 : 
<a href="https://velog.io/@ohzzi/Spring-HandlerInterceptor%EC%9D%98-%EB%8F%99%EC%9E%91%EC%9D%84-%EC%96%B4%EB%85%B8%ED%85%8C%EC%9D%B4%EC%85%98%EC%9C%BC%EB%A1%9C-%EA%B4%80%EB%A6%AC%ED%95%B4%EB%B3%B4%EC%9E%90">
[Spring] HandlerInterceptor의 동작을 어노테이션으로 관리해보자 </a> 