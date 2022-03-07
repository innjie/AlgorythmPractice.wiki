# Binary_Collections

## 2022.03 Programmers Lecture Binary

### [CODE PAGE](https://github.com/innjie/AlgorythmPractice/blob/master/src/com/company/practice/programmers/lecture/Binary.java)


### Tips
> Stream을 사용하여 코드를 간략화 할 수 있다. (자주 연습할것!!)

```java
int max = IntStream.of(budgets).max().orElse(0);
int sum = IntStream.of(budgets)
                    .map(b -> Math.min(b, mid))
                    .sum();
```



