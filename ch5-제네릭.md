# 5장 제네릭



## 아이템 26. Raw 타입은 사용하지 말라



- 클래스와 인터페이스 선언에 **타입 매개변수(type parameter)**가 쓰이면, 이를 ***제네릭 클래스 혹은 제네릭 인터페이스***

- 제네릭 클래스와 제네릭 인터페이스를 통틀어 Generic type 
- 제네릭 타입은 일련의 매개변수화 타입(parameterized type)을 정의. ex) `List<String> list ` 여기서 꺽쇠 부분에 들어가는게 매개변수화 타입.
- 다시 Raw 타입이란? `List<e> 에서 List` Raw타입을 쓰지 말라는 말은 무슨 말인가? 
  \> **제네릭 타입에서 타입 매개변수를 사용하지 않는 것을 말한다.**
- 로 타입은 타입선언에서 제네릭 타입 정보가 전부 지워진 것처럼 동작한다.
- 이런 타입을 만든 이유는 이는 제네릭이 도입되기 전 코드와 호환을 위함이다.


_[컬렉션의 로 타입]_
```java
private final Collection stamps = ...;
stamps.add(new Coin(...)); // 엉뚱한 객체가 들어가도 컴파일 후 실행이 된다. (경고는 발생)
```
_[반복자의 로 타입]_
```java
for (Iterator i = stamps.iterator(); i.hasNext(); ) {
	Stamp stamp = (Stamp) i.next(); // ClassCastException 발생
	stamp.cancel();
}
```

***위와 같이 작성할 경우 Raw 타입을 활용할 경우 제네릭의 장인 타입 안전성과 코드 상의 표현력을 잃어버리게 된다.***





제네릭 타입을 쓰고 싶지만 실제 타입 매개변수가 무엇인지 신경 쓰고 싶지 않다면 물음표(?) 을 사용하자. - **비한정적 와일드 카드** 사용하기

```java
static int numElementsInCommon(Set s1, Set s2) {...} // 동작은 하지만 타입 안정적이지 못하다.
static int numElementsInCommon(Set<?> s1, Set<?> s2) {...} // 와일드카드를 사용함으로써 타입에 안정적이다.
```

[참고자료]

https://javarevisited.blogspot.com/2012/04/what-is-bounded-and-unbounded-wildcards.html

Tip) Type parameter의 naming convention**

- E - Element (used extensively by the Java Collections Framework)
- K - Key
- N - Number
- T - Type
- V - Value
- S, U, V etc. - 2nd, 3rd, 4th types



반대로 Raw 타입을 쓰면 좋은 예?

1. 예외 1: class 리터럴에는 로타입을 사용해야 한다.  
   ex) List.class, String[].class, int.class는 허용하고 List\<String>.class 와 List<?>.class 는 허용 안한다.

2. 예외 2: instanceof 연산자를 이용한 타입 확인  

   ```java
   if(o instanceof Set){
     Set<?> s = (Set<?>) o;
     ...
   }
   
   // o의 타입이 Set임을 확인한 다음 와일드카드 타입인 Set<?>로 형변환해야 한다. 이는 검사 형변환이므로 컴파일러 경고가 뜨지 않는다.
   ```

   

## 아이템 27. 비검사 경고를 제거하라

제네릭을 사용하면 다양한 컴파일러 경고를 보게 된다.

- 비검사 형변환 검사
- 비검사 메서드 호출 경고
- 비검사 매개변수화 가변인수 타입경고
- 비검사 메서드 호출 경고



결론.

- 할수 있는한 모든 비검사 경고를 제거하는 것이 좋다.

- 경고를 제거할 수 없는 경우도 있으며 이럴 경우 개발자의 확신하에 *@SuppressWarnings(“unchecked”)* 애너테이션을 통해 경고를 숨긴다.

- 어노테이션의 적용 범위는 가능한 좁게 하는 것이좋다. 또한 경고를 무시해도 안전한 이유를 주석을 통해 명시해주는 것이 좋다.

  ```java
  
  ```

  

## 아이템 28. 배열보다는 리스트를 사용하라



- 배열과 제네릭 타입의 2가지 차이
  1. 배열은 공변, 즉- Sub가 Super의 하위 타입이라면 배열 Sub[]의 하위타입이 된다. 반면, 제네릭은 불공변. 즉, 서로 다른 Type1과 Type2가 있을 때, List<Type1>은 List<Type2>의 하위타입도 아니고 상위 타입 아님.
  2. 배열의 실체화(reify). 배열은 런타임에도 자신이 담기로 한 원소의 타입을 인지하고 확인. 반면에 제네릭은 타입 정보가 런타임에는 소거(erasure)   
     즉, 원소 타입을 컴파일 타임에만 검사하며 런타임에는 알 수조차 없다는 뜻으로, **소거는** 제네릭이 지원되기 전의 레거시 코드와 제네릭 타입을 함께 사용할 수 있게 해주는 매커니즘.  
     예외도 존재) new List<E>[], new List<String>[], new E[] 식으로 작성하면 제네릭 배열 생성 오류 발생.



## 아이템 29. 이왕이면 제네릭 타입으로 만들라

## 아이템 30. 이왕이면 제네릭 메서드로 만들라

## 아이템 31. 한정적 와일드카드를 사용해 API 유연성을 높이라

## 아이템 32. 제네릭과 가변인수를 함께 쓸 때는 신중하라

## 아이템 33. 타입 안전 이종 컨테이너를 고려하라