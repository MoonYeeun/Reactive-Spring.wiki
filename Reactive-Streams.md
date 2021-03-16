### Reactive Streams 
- "Reactive Programming 을 위한 명세"
- "Reactive Streams" 에 정의된 인터페이스를 구현하여 "Reactive Programming"을 구현할 수 있다.
  
> Reactive Programming ? 
> - New Programming paradigm.
> - Asynchronous and Non Blocking.
> - Data flow as an **Event/Message Driven** stream.
> - Functional Style code.
> - Back Pressure on Data Streams.

<img width="450" alt="스크린샷 2021-03-16 오후 11 05 51" src="https://user-images.githubusercontent.com/34999925/111322373-349af700-86ac-11eb-96fc-1434bd51763c.png">

### Reactive Streams Interface
- Publisher

  - Represents the **Data Source**
      - Database
      - External Service etc 
```java
public interface Publisher<T> {
  public void subscribe(Subscriber<?super T> s);
}
```
     


- Subscriber
```java
public interface Subscriber<T> {
  public void onSubscribe(Subscription s);
  public void onNext(T t);
  public void onError(Throwable t);
  public void onComplete():
}
```
- Subscription
```java
public interface Subscription {
  public void request(long n);
  public void cancel();
}
```
- Processor

### Publisher / Subscriber Event Flow
<img width="554" alt="스크린샷 2021-03-16 오후 11 14 59" src="https://user-images.githubusercontent.com/34999925/111323670-71b3b900-86ad-11eb-8db6-acb7025da13c.png">