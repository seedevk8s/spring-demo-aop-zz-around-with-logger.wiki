@Around 적용결과 확인하기 위해 Logger추가함
: 
1)getFortune() 실행전에 아래 결과 출력됨
=====================>>> Executing @Around on method: TrafficFortuneService.getFortune()
7월 25, 2019 9:27:51 오후 com.luv2code.aopdemo.aspect.MyDemoLoggingAspect aroundGetFortune
정보: 
===========> Duration: 5.046 seconds

2)getFortune() 실행후에 아래 결과 출력됨
My fortune is: Expect heavy traffic this morning
7월 25, 2019 9:27:51 오후 com.luv2code.aopdemo.AroundWithLoggerDemoApp main
정보: Finished