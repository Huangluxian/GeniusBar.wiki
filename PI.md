# 有趣的寻找PI近似值的方法

## 原理

1. 生成 n 个 `[0, 1)` 的 随机数，即可以理解为生成的点构成坐标轴上第二象限的**正方形**；
2. 求出 n 个点中，落在半径为 1 的**扇形**中的点的数量，记为 `circle_n`；
3. 由于 
```
扇形的面积/正方形的面积 = 半径为1的圆的面积/边长为2的正方形的面积
```
可以知道
```
circle_n/n = Pi/4
Pi = circle_n/n*4
```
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