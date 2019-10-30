참고)
https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc
https://www.baeldung.com/exception-handling-for-rest-with-spring
https://springboot.tistory.com/25

### 1. @ResponseStatus 사용
<details><summary style="font-size:15px">보기</summary>
  
---

Method나 Exception에 status code, 와 reason을 마킹하여 어떻게 리턴할 지 정의

컨트롤러에서 던져질 Exception에 @ResponseStatus 추가
ResponseStatusExceptionResolver에 등록되어 처리됨
```
 @ResponseStatus(value=HttpStatus.NOT_FOUND, reason="No such Order")  // 404
 public class OrderNotFoundException extends RuntimeException {
     // ...
 }


 @RequestMapping(value="/orders/{id}", method=GET)
 public String showOrder(@PathVariable("id") long id, Model model) {
     Order order = orderRepository.findOrderById(id);

     if (order == null) throw new OrderNotFoundException(id);

     model.addAttribute(order);
     return "orderDetail";
 }
```
---

</details>


### 2. @ExceptionHandler 사용
<details><summary style="font-size:15px">보기</summary>
  
---

ExceptionHandlerMethodResolver에 등록되어 처리됨

##### 1. @ResponseStatus 어노테이션 없이 예외를 처리한다 (보통 당신이 작성하지않은 선정의된 예외들)
##### 2. 전용 에러 화면으로 이동
##### 3. 사용자가 정의한 화면으로 이동. 

```
@Controller
public class ExceptionHandlingController {

  // @RequestHandler methods
  ...
  
  // Exception handling methods
  
  // Convert a predefined exception to an HTTP Status code
  @ResponseStatus(value=HttpStatus.CONFLICT,
                  reason="Data integrity violation")  // 409
  @ExceptionHandler(DataIntegrityViolationException.class)
  public void conflict() {
    // Nothing to do
  }
  
  // Specify name of a specific view that will be used to display the error:
  @ExceptionHandler({SQLException.class,DataAccessException.class})
  public String databaseError() {
    // Nothing to do.  Returns the logical view name of an error page, passed
    // to the view-resolver(s) in usual way.
    // Note that the exception is NOT available to this view (it is not added
    // to the model) but see "Extending ExceptionHandlerExceptionResolver"
    // below.
    return "databaseError";
  }

  // Total control - setup a model and return the view name yourself. Or
  // consider subclassing ExceptionHandlerExceptionResolver (see below).
  @ExceptionHandler(Exception.class)
  public ModelAndView handleError(HttpServletRequest req, Exception ex) {
    logger.error("Request: " + req.getRequestURL() + " raised " + ex);

    ModelAndView mav = new ModelAndView();
    mav.addObject("exception", ex);
    mav.addObject("url", req.getRequestURL());
    mav.setViewName("error");
    return mav;
  }
}

```

에러 화면에 exception stack trace가 보이지 않도록 하라.
주석에 추가하면, 사용자에게는 간결한 에러를, 개발자는 주석으로 정확한 에러를 파악할 수 있다.
단, 보안에 주의할 것!
---

</details>


### 3. @ControllerAdvice
<details><summary style="font-size:15px">보기</summary>
  
---

컨트롤러별로 에러 핸들링은 불가능하다.
어노테이션 기반 인터셉터라고 생각할 수 있겠다.

```
@ControllerAdvice
class GlobalControllerExceptionHandler {
    @ResponseStatus(HttpStatus.CONFLICT)  // 409
    @ExceptionHandler(DataIntegrityViolationException.class)
    public void handleConflict() {
        // Nothing to do
    }

  @ExceptionHandler(value = Exception.class)
  public ModelAndView
  defaultErrorHandler(HttpServletRequest req, Exception e) throws Exception {
    // If the exception is annotated with @ResponseStatus rethrow it and let
    // the framework handle it - like the OrderNotFoundException example
    // at the start of this post.
    // AnnotationUtils is a Spring Framework utility class.
    if (AnnotationUtils.findAnnotation
                (e.getClass(), ResponseStatus.class) != null)
      throw e;

    // Otherwise setup and send the user to a default error-view.
    ModelAndView mav = new ModelAndView();
    mav.addObject("exception", e);
    mav.addObject("url", req.getRequestURL());
    mav.setViewName(DEFAULT_ERROR_VIEW);
    return mav;
  }

}

```
---

</details>


### 4. HandlerExceptionResolver
<details><summary style="font-size:15px">보기</summary>
  
---

DispatcherServlet init 시, handlerExceptionResolver들을 등록.
doDispach() 마지막에 호출하는  processDispatchResult() 메서드에서 에러 처리.

**기본 형태**
```
public interface HandlerExceptionResolver {
    ModelAndView resolveException(HttpServletRequest request, 
            HttpServletResponse response, Object handler, Exception ex);
}
```

**등록 방법**
```
@Configuration
@EnableWebMvc  // Optionally setup Spring MVC defaults (if you aren't using
               // Spring Boot & haven't specified @EnableWebMvc elsewhere)
public class MvcConfiguration extends WebMvcConfigurerAdapter {
  @Bean(name="simpleMappingExceptionResolver")
  public SimpleMappingExceptionResolver
                  createSimpleMappingExceptionResolver() {
    SimpleMappingExceptionResolver r =
                new SimpleMappingExceptionResolver(); // Spring에서 기본 제공하는 HandlerExceptionResolver  구현체. 필요에 따라 SimpleMappingExceptionResolver를 상속받아 커스텀할 수 있다.

    Properties mappings = new Properties();
    mappings.setProperty("DatabaseException", "databaseError");
    mappings.setProperty("InvalidCreditCardException", "creditCardError");

    r.setExceptionMappings(mappings);  // None by default. 에러 별 페이지 설정
    r.setDefaultErrorView("error");    // No default. 기타 에러 페이지 설정
    r.setExceptionAttribute("ex");     // Default is "exception". 화면에서 exception 접근할 수 있는 이름
    r.setWarnLogCategory("example.MvcLogger");     // No default
    return r;
  }
  ...
}

```
---

</details>


### 5. ResponseStatusException  사용 (spring 5 이상에서 지원)
<details><summary style="font-size:15px">보기</summary>
  
---

```
@GetMapping(value = "/{id}")
public Foo findById(@PathVariable("id") Long id, HttpServletResponse response) {
    try {
        Foo resourceById = RestPreconditions.checkFound(service.findOne(id));
 
        eventPublisher.publishEvent(new SingleResourceRetrievedEvent(this, response));
        return resourceById;
     }
    catch (MyResourceNotFoundException exc) {
         throw new ResponseStatusException(
           HttpStatus.NOT_FOUND, "Foo Not Found", exc);
    }
}

```
장점 : 
1. 프로토 타입에 좋음 : 빠르게 간단한 방법을 구현할 수 있음
2. 하나의 타입에서 여러 status 결과를 매핑할 수 있음. @ExceptionHandler와의 커플링을 해결할 수 있다.
3. 커스텀 Exception을 생성하지 않아도 된다.
4. 프로그래밍 방식으로 예외를 생성 할 수 있으므로 예외 처리를보다 효과적으로 제어할 수 있다.

단점 : 
1. 프로그램 전체적인 에러 처리가 힘들다.
2. 중복코드가 발생한다.
---

</details>





