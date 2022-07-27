# Java_Collections

## Effective Java
### 자바의 지원 타입
<img src="https://user-images.githubusercontent.com/36806124/156395465-2ca988f5-10aa-4f54-9f88-dc43467468d9.png" width="600px" height="300px" title="types" alt="RubberDuck"></img>

<hr/>

### Builder 패턴
생성자를 사용하다 보면 많은 파라미터들을 할당해야할 때가 있다.
파라미터를 할당하는 과정에서 우리는 총 세가지 방법을 사용할 수 있다.

1. 점층적 생성자 패턴

2. 자바 빈즈 패턴

3. 빌더 패턴

#### 점층적 생성자 패턴
필수 매개변수만 받는 생성자, 선택 매개변수를 n개까지 받는 생성자를 하나씩 생성한다.
그리고 필요에 따라 해당하는 생성자를 호출하여 사용하는 방식이다.
불가능한 방법은 아니지만, 실제 사용하기에 의미를 파악하기도 어렵고, 클라이언트 코드를 작성하거나 읽기 어려운 단점이 생긴다.
이 단점을 보완하기 위해 자바 빈즈 패턴이 등장했다.

#### 자바 빈즈 패턴
매개변수가 없는 생성자로 객체를 먼저 만들고, setter 메소드로 매개변수의 값을 설정하는 방식이다.
인스턴스를 만들기 쉽고, 읽기에도 훨씬 편하다.
단점은 setter 메소드를 매개변수 개수만큼 호출해야 하는 것이다.
그리고, 객체를 완전히 생성하기 전까지는 일관성이 유지되지 않는다. 때문에 클래스를 불변으로 만들 수 없다.
이러한 단점을 보완하기 위해 freeze 메소드가 있지만, 컴파일러가 확인할 방법이 없어 런타임 오류를 유발한다.

#### 빌더 패턴
필수 매개변수만으로 생성자를 호출해 빌더 객체를 만드는 방식이다.
필수 매개변수가 포함된 생성자 객체를 가지고 setter 메소드들로 추가 매개변수를 설정한다.
마지막으로 builder()를 호출해 불변 객체를 생성한다.

빌더 패턴은 계층적 구조에서 사용하기에 용이하다.
하위 클래스를 추상적으로 정의하고 구체화하는 방법도 가능하다.
builder를 활용해 하위 클래스를 반환하는 것을 공변 반환 타이핑이라고 한다.

<hr/>

### 의존 객체 주입
사용하는 자원에 따라 동작이 달라지는 크래스에는 유틸리티 / 싱글턴 방식이 적합하지 않다.
-> 인스턴스 생성 시 생성자에 필요한 자원을 전달하도록 의존 객체 주입을 사용한다.
-> 클래스의 유연성, 재사용성, 테스트 용이성을 개선한다.

<hr/>

### Comparable 구현
> 인터페이스 구현에 적합한 상황
알파벳, 숫자, 연대 같이 순서가 명확한 값 클래스 구현 시

#### 예제
```java
private static final Comparator<PhoneNumber> COMPARATOR = comparingInt((PhoneNumber pn ) -> pn.areaCode)
                                                            .thenComparingInt(pn -> pn.prefix)
                                                            .thenComparingInt(pn -> pn.lineNum);

public int compareTo(PhoneNumber pn) {
    return COMPARATOR.compare(this, pn);
}
```

- 첫 `comparingInt`는 객체 참조를 int타입 키에 매핑하여 키를 기준으로 순서를 정하는 비교자를 반환
- 앞에서 비교 시 같을 경우 `thenComparingInt`로 계속 비교함

#### 주의 (금지)
추이성을 위배하는 해시코드 값의 차를 기준으로 하는 비교자이다.

```java
static Comparator<Object> hashCodeOrder = new Comparator<>() {
    public int compare(Object o1, Object o2) {
         return o1.hashCode() - o2.hashCode();
    }
}
```
이 방법은 정수 오버플로를 일으키거나 부동소수점 계산 방식에 따른 오류가 발생할 수 있다.
대신 다음의 두가지 방법을 사용할 수 있다.

```java
// CASE 1
static Comparator<Object> hashCodeOrder = new Comparator<>() {
    public int compare(Object o1, Object o2) {
         return Integer.compare(o1.hashCode(), o2.hashCode());
    }
}

//CASE 2
static Comparator<Object> hashCodeOrder = Comparator.comparingInt(o -> o.hashCode());

```
### 클래스와 멤버의 접근 제한
> 의도치 않게 API로 공개되는 상황을 방지

1. `public` 클래스의 인스턴스 필드는 `public`이 아니어야 한다.
public 가변 필드를 갖는 클래스는 스레드에 안전하지 않다.

2. 클래스에서 `public static final` 배열 필드를 두거나 반환하는 접근자 금지

<hr/>

### 불변 객체

#### 불변 객체 작성 규칙
1. 상태 변경 메소드 제공 X
2. 클래스 확장 X
3. 모든 필드를 `final`로 선언
4. 모든 필드를 `private`로 선언
5. 자신 외 가변 컴포넌트에 접근 제한

#### 불변 객체 특징
- 스레드에 안전하여 동기화 필요 없음
- 생성 시점의 상태를 끝까지 유지하는 단순함
- 자유로운 공유와 불변 객체끼리의 내부 데이터 공유 가능
- 실패 원자성 (상태가 유지되므로 불일치상태에 빠질 가능성이 없음)
- 값이 다르면 독립 객체로 생성
- 생성자는 불변식 설정이 모두 완료된, 초기화가 완벽히 끝난 상태의 객체를 생성해야 함.

