`키워드, 블록 미정`

* 주석

```
// comment
/* comment */
```

* 상수
```
const _name_:_type_ = _initializer_
```
> byte, char(unicode), integer(64bit), number, string, boolean
> 상수에 unit 을 넣었으면 좋겠다. m, cm, mm, kg, s(sec), min

* 변수 선언
```
var _name_:_type_
```

* 조건
```
if _exprs_ then statements else statements end

() => if {} => stdout
() => not if {} => stdout
() => if not {} => stdout

```

* 반복
```
for(0,100) => stdout
for(0,100) => value * 2 => stdout
for(0,100) => (x) { return x * 2 } => stdout
[0, 1, 2, 3, 4, 5] => sum => stdout
```

* class 없이 struct 존재 - method 는 없이 별도의 순수 함수로만 처리
```c
type Transform
{
    Position: Position;
}

Translate(t, Vector3(0,0,0))
```

> Immutable 을 넣고 싶은데, 고민이 필요하다


* property 에 별도로 semantic 추가 가능
```c
semantic Vector3 Position;

type Transform 
{
    position: Position;
}
```
> 긍데 이거 뭐 이렇게 하면 프로퍼티 이름과 semantic 이 둘다 있는게 의미가 있나 싶기도 함
```c
semantic Vector3 Position;

type Transform 
{
    Position;

    int dummy;
}
```
> 이런 식이 나으려나

* mixin - 여러 struct 를 모아서 하나의 타입으루다....

```c
semantic Vector3 Position;

type Tranform
{
    position: Position;
}

type Rigidbody
{
    position: Position;
}

type BaseModel = Transform + Rigidbody;

-> Semantic 에 의해 BaseModel 은 Vector3 Position 을 하나 갖는 타입이 됨.
-> Transform 의 기능이나 Rigidbody 둘다 사용 가능
```

* extension? modify?

main 모듈에서 수정 가능
```
// 어딘가에 정의 되어 있는 녀석
semantic Vector3 Position;

// 현재 모듈에서 정의된 녀석
semantic Vector2 Position;
-> Position semantic 을 쓰는 녀석들은 다 Vector2 로 대동 단결
```

```
semantic float HP;

type Stat {
    HP;
    int MP;
}

type Stat = Stat + {
    int Shield;
}

-> Stat 을 쓰는 녀석은 Shield 가 다 포함됨.
```

```
type Stat = Stat - {
    MP;
}

-> Stat 을 쓰는 녀석에 MP 기 다 빠짐.
```

* reactive ?

```c
(model.Position + Vector3(0,1,0)) => nameTag.Position /* model.Position 이 바뀌면 nameTag.Position 에 대입?, nameTag.Position 을 얻으면 model.Position + Vector3(0,1,0) 계산? */
model.TotalHP <= (HP + Shield)  /* TotalHP 를 얻으면 계산함 */
```

