# 有趣的寻找PI近似值的方法

## 原理

## 示例代码

1. Java

```java
    private static double findPI (int n) {
	double squarePoints = n;
	double circlePoints = 0;
	for (int i = 0; i < squarePoints; i++) {
	    double x = Math.random();
	    double y = Math.random();
	    if (x * x + y * y < 1) {
		circlePoints++;
	    }
	}
	return circlePoints / squarePoints * 4;
    }
```

2. Python

```python
    import random

    def findPI (n):
	squarePoints = n;
	circlePoints = 0;
	for i in xrange(squarePoints):
	    x = random.random();
	    y = random.random();
	    if (x * x + y * y < 1):
		circlePoints += 1;
	return circlePoints / float(squarePoints) * 4;
```