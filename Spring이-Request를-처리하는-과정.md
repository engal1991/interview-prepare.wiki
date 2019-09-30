참고 : http://blog.naver.com/PostView.nhn?blogId=duco777&logNo=220605479481

1. getHandler()
    - HandlerMapping 검색
    - 등록되어있는 interceptor 검색
2. getHandlerAdapter()
    - HandlerAdapter 검색
3. applyPreHandle()
    - interceptor prehandle 수행
4. ha.handle()
    - argument resolver / messge converter를 이용하여 파라미터 매핑
    - controller 수행
    - messageConverter를 이용하여 response 값 생성
5. applyDefaultViewName()
    - view Name 결정
6. applyPostHandle()
    - interceptor postHandle 수행
7. processDispatchResult()
    - view resolver를 통해, 화면 렌더
