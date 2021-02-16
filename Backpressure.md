### Backpressure
- Subscriber controls the data flow from the Publisher  
  
  ex) 일반적인 data flow : `unbounded 로 모든 데이터 요청` <img width="650" alt="스크린샷 2021-02-17 오전 1 45 12" src="https://user-images.githubusercontent.com/34999925/108094706-6e370d00-70c2-11eb-896b-a9abd076d557.png">

  ex) back pressure : `특정 개수의 데이터 요청`  <img width="650" alt="스크린샷 2021-02-17 오전 1 48 09" src="https://user-images.githubusercontent.com/34999925/108094708-6f683a00-70c2-11eb-9f05-ca0c11dca3bd.png">

```java
    @Test
    public void backPressure1() {
        Flux<Integer> finiteFlux = Flux.range(1, 10).log();

        StepVerifier.create(finiteFlux)
                .expectSubscription()
                .thenRequest(1)
                .expectNext(1)
                .thenRequest(1)
                .expectNext(2)
                .thenCancel()
                .verify();
    }

    @Test
    public void backPressure2() {
        Flux<Integer> finiteFlux = Flux.range(1, 10).log();

        finiteFlux.subscribe((e) -> System.out.println("Element is " + e),
                (e) -> System.err.println("Exception is : " + e),
                () -> System.out.println("Done"),
                (subscription -> subscription.request(2))); // 결과 : 1, 2
    } 

    @Test
    public void customized_backPressure() {
        Flux<Integer> finiteFlux = Flux.range(1, 10).log();

        finiteFlux.subscribe(new BaseSubscriber<Integer>() {
            @Override
            protected void hookOnNext(Integer value) {
                request(1);
                System.out.println("Value received is : " + value) ;

                if(value == 4) cancel();
            }
        });
    }
```
