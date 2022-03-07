# Sort_Collections

## 2022.03 Programmers Lecture Sort

### [CODE PAGE](https://github.com/innjie/AlgorythmPractice/blob/master/src/com/company/practice/programmers/lecture/Sort.java)


### Tips
> 직접 구현보다는 제공하는 라이브러리를 활용할 것

> 역순 정렬은 Comparator를 활용한다

```java
Arrays.sort(numberToString, new Comparator<String>() {
            @Override
            public int compare(String o1, String o2) {
                //내림차순 정렬
                return (o1 + o2).compareTo(o2 + o1);
            }
        });
```
람다식으로는 이렇게 표현할 수 있다.

```java
Arrays.sort(numberToString, (o1, o2) -> (o1 + o2).compareTo(o2 + o1));
```
> 문자열의 첫번째 값을 비교할 때는 charAt보다는 startsWith을 사용한다.
