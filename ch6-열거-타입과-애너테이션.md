# 6장 열거 타입과 애너테이션

 특수한 목적의 참조 타입 두가지

- 클래스의 일종인 열거 타입(enum; 열거형)
- 인터페이스의 일종인 애너테이션

잘 쓰는 방법은?

## 아이템 34. int 상수 대신 열거 타입을 사용하라

- 정수 열거 패턴은 비추천, 열거 타입은 추천  

  ```java
  public static final int APPLE_FUJI = 0;
  public static final int APPLE_PIPPIN = 1;
  public static final int APPLE_GRANNY_SMITH = 2;
  
  public static final int ORANGE_NAVEL = 0;
  public static final int ORANGE_TEMPLE = 1;
  public static final int ORANGE_BLOOD = 2;
  ```

**정수 열거 패턴의 단점은?**  

타입 안전을 보장할 방법이 없으며 표현력도 좋지 않다. 

더군다나, 동등연산자(==) 로 비교하더라도 컴파일러는 아무런 경고 메세지를 출력하지 않는다. 자바는 정수 열거 패턴을 위한 별도 이름공간(namespace)을 지원하지 않기 때문에 어쩔 수 없이 접두어를 써서 이름 충돌을 방지. **그러나 이는 깨지기 쉽다.**

 이런 단점을 극복하기 위한 수단으로 **열거 타입(enum type)**

```java
public enum Apple {PUJI, PIPPIN, GRANNY_SMITH}
public enum Orange {NAVEL, TEMPLE, BLOOD}
```



***자바 열거 타입 자체는 클래스이며, 상수 하나당 자신의 인스턴스를 하나씩 만들어 public static final 필드로 공개***

열거 타입은 밖에서 접근할 수 있는 생성자를 제공하지 않으므로 사실상 final. *따라서 클라이언트가 인스턴스를 직접 생성하거나 확장할 수 없으니 열거 타입 선언으로 만들어진 인스턴스들은 딱 하나씩만 존재함을 보장*

- 열거 타입은 컴파일타임 타일 안전성을 보장.
- 완전한 형태의 클래스라서 단순한 정숫값인 다른 언어의 열거 타입보다 휠씬 강력
- 각자의 이름공간이 주어짐
- 싱글턴이 보장
- Object메서드들과 Comparable, Serializable을 미리 구현해놓음
- 메서드나 필드를 추가할 수 있고, 인터페이스를 구현하게 할 수도 있다.

```java
// 코드 34-3 데이터와 메서드를 갖는 열거 타입 (211쪽)
public enum Planet {
    MERCURY(3.302e+23, 2.439e6),
    VENUS  (4.869e+24, 6.052e6),
    EARTH  (5.975e+24, 6.378e6),
    MARS   (6.419e+23, 3.393e6),
    JUPITER(1.899e+27, 7.149e7),
    SATURN (5.685e+26, 6.027e7),
    URANUS (8.683e+25, 2.556e7),
    NEPTUNE(1.024e+26, 2.477e7);

    private final double mass;           // 질량(단위: 킬로그램)
    private final double radius;         // 반지름(단위: 미터)
    private final double surfaceGravity; // 표면중력(단위: m / s^2)

    // 중력상수(단위: m^3 / kg s^2)
    private static final double G = 6.67300E-11;

    // 생성자
    Planet(double mass, double radius) {
        this.mass = mass;
        this.radius = radius;
        surfaceGravity = G * mass / (radius * radius);
    }

    public double mass()           { return mass; }
    public double radius()         { return radius; }
    public double surfaceGravity() { return surfaceGravity; }

    public double surfaceWeight(double mass) {
        return mass * surfaceGravity;  // F = ma
    }
}
```

 ***열거 타입 상수 각각을 특정 데이터와 연결지으려면 생성자에서 데이터를 받아 인스턴스 필드에 저장하면 된다.***

: 열거 타입은 근본적으로 불편이라 모든 필드는 final이어야 한다. 필드는 public으로 선언해도 되지만, private 으로 두고 별도의 public 접근자 메서드를 두는 게 낫다.

```java
package effectivejava.chapter6.item34;

// 어떤 객체의 지구에서의 무게를 입력받아 여덟 행성에서의 무게를 출력한다. (212쪽)
public class WeightTable {
   public static void main(String[] args) {
      double earthWeight = Double.parseDouble(args[0]);
      double mass = earthWeight / Planet.EARTH.surfaceGravity();
      for (Planet p : Planet.values())
         System.out.printf("%s에서의 무게는 %f이다.%n",
                           p, p.surfaceWeight(mass));
   }
}
```

### 1.  열거 타입에서 상수를 제거하면?

- 제거한 상수를 참조하지 않는 코드에서는 아무 영향이 없다.

열거 타입을 선언한 클래스 혹은 그 패키지에서만 유용한 기능은 private이나 package-private 메서드로 구현. 이렇게 구현된 열거 타입 상수는 자신을 선언한 클래스 혹은 패키지에서만 사용할 수 있는 기능을 담게 한다.



### 2. 상수마다 동작이 달라져야 하는 상황이 있을 수 있다, 이를 구현하는 방식으로 먼저 switch문을 이용해 상수의 값에 따라 분기하는 방법을 보자.

```java
public enum Operation {
  PLUS, MINUS, TIMES, DIVIDE;
  
  //상수가 뜻하는 연산을 수행
  public double apply(double x, double y){
    switch(this){
      case PLUS: return x + y;
      case MINUS: return x - y;
      case TIMES: return x * y;
      case DIVIDE: return x / y;
    }
    throw new AssertionError("알 수 없는 연산: " + this);
  }
}
```

 *위 코드의 문제점은?*

- 새로운 상수를 추가하면 해당 case 문을 추가. 혹시라도 깜박한다면, 컴파일은 되지만 새로 추가한 연산을 수행하려 할 때 "알수 없는 연산"이라는 런타임오류를 내며 프로그램 종료.

... 아 정리했는데, 부분이 날라감...

## 아이템 35. ordinal 메서드 대신 인스턴스 필드를 사용하라

 ***ordinal?*** 
: 해당 메서드는 열거 타입은 해당 상수가 그 열거 타입에서 몇 번째 위치인지를 반환하는 메서드.



나쁜 예.

```java
public enum Ensemble {
  SOLO, DUET, TRIO, QUARTET, QUNITET, SEXTET, SEPTET, OCTET, NONET, DECTET;
  
  public int numberOfMusicians() {return orinal() + 1;}
}
```

 상수 선언 순서를 바꾸는 순간 numberOfMusicians가 오동작하며, 이미 사용 중인 정수와 값이 같은 상수는 추가할 방법이 없다.



```java
// 인스턴스 필드에 정수 데이터를 저장하는 열거 타입 (222쪽)
public enum Ensemble {
    SOLO(1), DUET(2), TRIO(3), QUARTET(4), QUINTET(5),
    SEXTET(6), SEPTET(7), OCTET(8), DOUBLE_QUARTET(8),
    NONET(9), DECTET(10), TRIPLE_QUARTET(12);

    private final int numberOfMusicians;
    Ensemble(int size) { this.numberOfMusicians = size; }
    public int numberOfMusicians() { return numberOfMusicians; }
}
```

 이렇게 해결 한다.





## 아이템 36. 비트 필드 대신 EnumSet을 사용하라.

 열거한 값들이 주로(단독이 아닌) 집합으로 사용될 경우, 예전에는 각 상수에 서로 다른 2의 거듭제곱 값을 할당한 정수 열거 패턴을 사용...? 응? 진짜?



```java
public class Text {
  public static final int STYPE_BOLD = 1 << 0;
  public static final int STYPE_ITALIC = 1 << 1;
  public static final int STYPE_UNDERLINE = 1 << 2;
  public static final int STYPE_STRIKETHROUGH = 1 << 3;
  
	public void applyStyles(int styles){ ... }
}
```

 비트 필드를 사용하면 비트별 연산을 사용해 합집합과 교집합 같은 집합 연산을 효율적으로 수행할 수 있지만, 비트 필드는 정수 열거 상수의 단점을 그대로 지니며, 추가로 해석하기가 휠씬 어렵다는 단점을 가지고 있다.



 EnumSet 클래스는 열거 타입 상수의 값으로 구성된 집합을 효과적으로 표현. Set 인터페이스를 완벽히 구현하며, 타입 안전하고, 다른 어떤 Set 구현체와도 함께 사용가능함. 하지만 EnumSet의 내부는 비트 백터로 구현.



완소가 총 64개 이하라면, 즉 대부분의 경우에 EnumSet 전체를 long 변수 하나로 표현하며 비트 필드에 비견되는 성능.



```java
public class Text {
  public enum Style { BOLD, ITALIC, UNDERLINE, STRIKETHROUGH }
  
  //어떤 Set을 넘겨도 되나, EnumSet이 가장 좋다.
  public void applyStyles(Set<Style> styles) { ... }
}

applyStyles 메서드에 EnumSet 인스턴스를 건네는 클라이언트 코드다. EnumSet은 집합 생성 등 당양한 기능의 정적 팩터리를 제공하는데, 다음 코드에서는 그중 of 메서드 사용.
```

` text.applyStyles(EnumSet.of(Style.BOLD, Style.ITALIC));`



> **열거할 수 있는 타입을 한데 모아 집합 형태로 사용한다고 해도 비트 필드를 사용할 이유는 없다.**  

## 아이템 37. ordinal 인덱싱 대신 EnumMap을 사용하라.

```java
package effectivejava.chapter6.item37;
import java.util.*;
import static java.util.stream.Collectors.groupingBy;
import static java.util.stream.Collectors.toSet;

// EnumMap을 사용해 열거 타입에 데이터를 연관시키기 (226-228쪽)

// 식물을 아주 단순하게 표현한 클래스 (226쪽)
class Plant {
    enum LifeCycle { ANNUAL, PERENNIAL, BIENNIAL }

    final String name;
    final LifeCycle lifeCycle;

    Plant(String name, LifeCycle lifeCycle) {
        this.name = name;
        this.lifeCycle = lifeCycle;
    }

    @Override public String toString() {
        return name;
    }

    public static void main(String[] args) {
        Plant[] garden = {
            new Plant("바질",    LifeCycle.ANNUAL),
            new Plant("캐러웨이", LifeCycle.BIENNIAL),
            new Plant("딜",      LifeCycle.ANNUAL),
            new Plant("라벤더",   LifeCycle.PERENNIAL),
            new Plant("파슬리",   LifeCycle.BIENNIAL),
            new Plant("로즈마리", LifeCycle.PERENNIAL)
        };
```



```java
// 코드 37-1 ordinal()을 배열 인덱스로 사용 - 따라 하지 말 것! (226쪽)
Set<Plant>[] plantsByLifeCycleArr =
  (Set<Plant>[]) new Set[Plant.LifeCycle.values().length];
for (int i = 0; i < plantsByLifeCycleArr.length; i++)
  plantsByLifeCycleArr[i] = new HashSet<>();
for (Plant p : garden)
  plantsByLifeCycleArr[p.lifeCycle.ordinal()].add(p);
// 결과 출력
for (int i = 0; i < plantsByLifeCycleArr.length; i++) {
  System.out.printf("%s: %s%n",
                    Plant.LifeCycle.values()[i], plantsByLifeCycleArr[i]);
}
```

- 위  코드에서 배열은 제네릭과 호환되지 않고, 비검사 형변환을 수행해야 하고 깔끔히 컴파일 되지 않을 것.

- 배열은 각 인덱스의 의미를 모르니 출력 결과에 직접 레이블을 달아야 한다. 가장 심각한 문제는 정확한 정숫값을 사용한다는 것을 직접 보증해야 한다.

- 정수는 열거 타임과 달리 타입 안전하지 않기 때문, 잘못된 값을 사용하면 잘못된 동작을 묵묵히 수행하거나( 운이 좋다면 ) ArrayIndexOutofBoundsException을 던짐.

```java
// 코드 37-2 EnumMap을 사용해 데이터와 열거 타입을 매핑한다. (227쪽)
Map<Plant.LifeCycle, Set<Plant>> plantsByLifeCycle =
  new EnumMap<>(Plant.LifeCycle.class);
for (Plant.LifeCycle lc : Plant.LifeCycle.values())
  plantsByLifeCycle.put(lc, new HashSet<>());
for (Plant p : garden)
  plantsByLifeCycle.get(p.lifeCycle).add(p);
System.out.println(plantsByLifeCycle);
```



```java
// 코드 37-3 스트림을 사용한 코드 1 - EnumMap을 사용하지 않는다! (228쪽)
System.out.println(Arrays.stream(garden)
                   .collect(groupingBy(p -> p.lifeCycle)));
```



```java
// 코드 37-4 스트림을 사용한 코드 2 - EnumMap을 이용해 데이터와 열거 타입을 매핑했다. (228쪽)
System.out.println(Arrays.stream(garden)
      .collect(groupingBy(p -> p.lifeCycle,() -> new EnumMap<(LifeCycle.class), toSet())));
```



## 아이템 38. 확장할 수 있는 열거 타입이 필요하면 인터페이스를 사용하라.
## 아이템 39. 명명 패턴보다 애너테이션을 사용하라.
## 아이템 40. @Override 애너테이션을 일관되게 사용하라.
## 아이템 41. 정의하려는 것이 타입이라면 마커 인터페이스를 사용하라.


