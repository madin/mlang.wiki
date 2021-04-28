console 을 예로 들면, 요녀석은 Producer, Consumer 동시에 수행

```
var ch: char
console => ch
```
> 입력을 ch 변수에 대입

```
var hello: string = "Hello"
hello => console
```
> "Hello" 를 출력

```
console => console
```
> 에코


string 도 특이한 녀석
```
hello => console
```
에서 hello 는 char stream 역할을 해서 console 에 하나씩 쏴주는 걸로 해야할까
데이터 타입으로 처리하고 console 이 string consumer 로 해야 할까
