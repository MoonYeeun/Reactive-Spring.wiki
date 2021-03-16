### Netty
- Netty is an asynchronous event-driven network application framework for rapid development of maintainable high performance protocol servers & clients.

- Netty is built on top of Java.

### Events in Netty
- Client requesting for a new connection is treated as an event. 
- Client requesting for data is treated as an event.
- Client posting for data is treated as an event.
- Errors are treated as event.

### Netty - channel
- channel : client - server 사이의 connection 나타낸다.
<img width="700" alt="스크린샷 2021-03-17 오전 12 08 16" src="https://user-images.githubusercontent.com/34999925/111332166-e63e2600-86b4-11eb-960e-e4115a837624.png">

- channel life cycle  

  <img width="400" alt="스크린샷 2021-03-17 오전 12 09 17" src="https://user-images.githubusercontent.com/34999925/111332331-0968d580-86b5-11eb-8f87-29560115e652.png">

### Event loop + Channel
<img width="800" alt="스크린샷 2021-03-17 오전 12 10 25" src="https://user-images.githubusercontent.com/34999925/111332532-3a490a80-86b5-11eb-952a-457302ee88b6.png">

### Event loop + Multiple Channel
<img width="777" alt="스크린샷 2021-03-17 오전 12 18 24" src="https://user-images.githubusercontent.com/34999925/111333786-5600e080-86b6-11eb-852c-0a1d4394e755.png">