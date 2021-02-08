### Reactor 는
- "Reactive Streams"의 구현체
- non blocking Reactive Programming 라이브러리
- 스프링 5에서 제공하는 Reactive Programming은 모두 Reactor를 기반으로 구현되어있다.

### Flux & Mono
`Reactive Streams 인터페이스 중에서 데이터를 제공하는 발행자 역할을 하는 Publisher의 구현체`

- Flux : 0-N 개의 데이터 전달  
  * 하나의 데이터를 전달할 때마다 `onNext` 이벤트 발생한다.  

  * Flux 내의 모든 데이터의 전달 처리가 완료되면 `onComplete` 이벤트 발생하며  

  * 데이터 전달과정에서 오류가 생길경우 `onError` 이벤트가 발생한다.

  <img width="669" alt="스크린샷 2021-02-08 오후 11 43 54" src="https://user-images.githubusercontent.com/34999925/107234982-917d0f00-6a67-11eb-977e-b5677fe75ddb.png">
   
  
- Mono : 0-1 개의 데이터 전달  
  <img width="685" alt="스크린샷 2021-02-08 오후 11 41 39" src="https://user-images.githubusercontent.com/34999925/107234666-3e0ac100-6a67-11eb-823f-bd8ec75c3f00.png">
   

### Flux를 생성하는 방법 
: Flux 클래스에서 제공하는 팩토리 메소드 사용
- **just**
- **range** : int 범위 지정하여 순차적인 데이터 생성 
- **fromArray, fromIterable, fromStream** : Array, Iterable, Streams 사용하여 Flux 생성
- **empty** : 아무 값도 전달하지 않는 Empty Flux 생성 

```java
    List<String> names = Arrays.asList("adam", "anna", "jack", "jenny");

    @Test
    public void fluxUsingJust() {
        Flux<String> stringFlux = Flux.just("Spring", "Spring Boot", "Reactive Spring").log();

        StepVerifier.create(stringFlux)
                .expectNext("Spring", "Spring Boot", "Reactive Spring")
                .verifyComplete();
    }

    @Test
    public void fluxUsingIterable() {
        Flux<String> namesFlux = Flux.fromIterable(names).log();

        StepVerifier.create(namesFlux)
                .expectNext("adam", "anna", "jack", "jenny")
                .verifyComplete();
    }

    @Test
    public void fluxUsingArray() {
        String[] names = new String[]{"adam", "anna", "jack", "jenny"};
        Flux<String> namesFlux = Flux.fromArray(names);

        StepVerifier.create(namesFlux)
                .expectNext("adam", "anna", "jack", "jenny")
                .verifyComplete();
    }

    @Test
    public void fluxUsingStream() {
        Flux<String> namesFlux = Flux.fromStream(names.stream());

        StepVerifier.create(namesFlux)
                .expectNext("adam", "anna", "jack", "jenny")
                .verifyComplete();
    }

    @Test
    public void fluxUsingRange() {
        Flux<Integer> integerFlux = Flux.range(1, 5);

        StepVerifier.create(integerFlux)
                .expectNext(1, 2, 3, 4, 5)
                .verifyComplete();
    }
```
> 위의 경우 request(unbounded) 실행 / unbounded 로 전달되면 내부적으로 request(MAX) 적용된다.   
> 즉 모든 데이터를 전달하라고 요청한다.  
- Flux는 subscribe 가 실행되기 전까지는 어떤 일도 발생하지 않는다.    
- Publisher는 구독이 되었을 경우에만 데이터를 Subscriber에게 전달한다.   
- 구독자가 Publisher 에게 구독하는 과정은 Publisher에 정의된 subscribe() 메소드 사용한다. 

### Mono를 생성하는 방법 
- just
- empty
- supplier

```java
    @Test
    public void monoUsingJustOrEmpty() {
        Mono<String> mono = Mono.justOrEmpty(null); // Mono.empty()

        StepVerifier.create(mono)
                .verifyComplete();
    }

    @Test
    public void monoUsingSupplier() {
        Supplier<String> stringSupplier = () -> "adam";
        Mono<String> stringMono = Mono.fromSupplier(stringSupplier);

        System.out.println(stringSupplier.get());
        
        StepVerifier.create(stringMono.log())
                .expectNext("adam")
                .verifyComplete();
    }
```
   
   

