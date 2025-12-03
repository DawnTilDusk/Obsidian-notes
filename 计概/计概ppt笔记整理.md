# 几种结构式类型
## 枚举
• typedef enum{枚举常量名1, ...} 枚举类型名; 
• typefdef enum {WHITE, BLACK} COLOR1;
• COLOR1 cr3,cr4;

## 结构体
```cpp
struct square { 
	struct point { 
		int x, y; 
	} p1, p2; 
} sq1;
```
结构体变量之间进行赋值时，系统将按成员一一对应赋值
对分量的访问一般通过“变量名.分量名”完成
分量的类型不能是正在定义的结构体类型

### 结构体直接init():
```cpp
struct student { 
	int num; 
	char name[20]; 
	char sex; 
} stu[3]={{89031, “Li Lin”, ‘M’}, 
		{89032, “Liu Ying”, ‘M’}, 
		{89036, “Wang Min”, ‘F’}
		};
```

一个指向结构体变量的指针就是该变量占据的内存段的起始地址。可以设一个指针变量，用来指向一个结构类型变量。

• 以下三种形式等价：
	①结构类型变量名.成员名 
	②(\*p).成员名 
	③P->成员名

### typedef
• 可以用typedef声明新的类型名来代替已有的类型名
• typedef int INTEGER; 
- int i,j; 与 INTERGER i,j; 等价
• typedef int DataType ; 
• DateType \*element ; 与int \*element; 等价

### 结构体支持构造类似__init()__函数初始化

```cpp
struct Person {
    string name;
    int age;

    // 无参构造
    Person() : name("未知"), age(0) {}

    // 仅传姓名（年龄默认0）
    Person(string n) : name(n), age(0) {}

    // 传姓名+年龄
    Person(string n, int a) : name(n), age(a < 0 ? 0 : a) {}
};

int main() {
    Person p1;          // 无参：name=未知，age=0
    Person p2("李四");  // 单参：name=李四，age=0
    Person p3("王五", 25); // 双参：name=王五，age=25
    return 0;
}
```

# 递归

## 辗转相除法的递归
```cpp
int gcd(int a, int b){
	int c;
	while(b){
		c = a%b;
		a = b;
		b = c;
	}
	return a;
}

int gcd_plus(int a, int b){
	if(!b) return a;
	return gcd_plus(b, a%b);
}

int lcm(int a, int b){
	return a*b / gcd(a, b);
}
```

### 全排列的递归实现
```cpp
void AllRange(char *pszStr, int k, int m) { 
	if (k == m) { 
		static int s_i = 1; 
		printf("第%3d个排列\t%s\n", s_i++, pszStr); 
		} 
		else { 
		for (int i = k; i <= m; i++) {
		//第i个字母（用的下标表示）分别与它后面的字母交换就能得到新的排列 
			Swap(pszStr + k, pszStr + i); 
			AllRange(pszStr, k + 1, m); 
			Swap(pszStr + k, pszStr + i); 
		} 
	} 
}
```

### 汉诺塔
```cpp
int move(int n, char a, char b, char c){
	static int cnt = 0;
	if(n == 1){
		printf("%d : %c -> %c\n", ++cnt, a, c);
		return cnt;
	}
	move(n-1, a, c, b);
	printf("%d : %c -> %c\n", ++cnt, a, c);
	move(n-1, b, a, c);
	return cnt;
}
```

# 贪心法
## 1. 烙饼问题的拓展——电池配对使用问题
### 问题描述：
电池只能两个一起使用，而每个电池的寿命不一致，输入n个电池分别的寿命，然后给出利用最充分的方案，以及最多能使用多长时间

### 思路：
我们先讨论一个小规模的问题
- 如果是两个电池，那么只能用完那个寿命较短的
- 如果是三个电池，我们假设寿命分别为$a, b, c\text{ and }a<b<c$ 考虑烙饼问题的方法，b, c, 先一起用k，然后c-k刚好可以与a和b-k一起用完$$c-k = a + b-k$$$$k = \frac{a+b-c}{2} > 0$$即满足三角形三边关系即可
- 如果有更多的电池呢？如果是整数，那么很好的思路是取出最小分度值的一半`0.5` 这样只需要维护一个堆，对堆顶的两个元素同时减去`0.5`,一直进行这样的操作，显然可以利用所有的能利用的电池寿命
	在这种情况下，什么时候用不完所有的电量呢？
	不难想到，如果有一个特别大，达到超过了其他所有之和，那么他和其他所有的搭配完依然会剩下$$\omega = x_n - \Sigma^{n-1}_{i=1}x_i$$这里的$\omega$的电量是无法使用的，则$$T_{max} = \frac{\Sigma_{i=1}^{n}x_i - \omega}{2} = \frac{1}{2}x_n + \Sigma_{i=1}^{n-1}x_i$$
- 如果电池的寿命都是实数呢？之前的构造方案好像行不通了！
	但是我们还是可以想要把n个电池的问题化归成n-1规模的问题
	于是乎我们猜想如果一直用最大的电池减去最小的电池，每次操作之后都能继续满足我们设置的条件`最大的电池容量小于其他之和`，这样就一定能回到n=3的情况，问题解决
- 我们现在证明这个构造是正确的：
	假设$x_1, x_2, ..., x_n$是已经排好序的电池，且满足$$x_n < \Sigma^{n-1}_{i=1}x_i$$
	那么现在同时使用$x_1$和$x_n$： $x_1$耗尽，$x_n$变成$x_n - x_1$
	然后重新排序
	case 1. $x_n-x_1$依然最大
		此时n-1个电池排序为$x_2, ..., x_{n-1}, x_n-x_1$， 于是$$(x_n-x_1) - \Sigma^{n-1}_{i=2}x_i = x_n - \Sigma^{n-1}_{i=1}x_i<0$$则依然满足$$(x_n-x_1) < \Sigma^{n-1}_{i=2}x_i$$
	case 2. $x_{n-1}$最大
		此时n-1个电池排序为$x_2, ...,x_n-x_1, ..., x_{n-1}$， 于是$$x_{n-1} - (x_n-x_1) - \Sigma^{n-2}_{i=2}x_i < x_{n-1} - x_n + x_1 - x_2 < 0$$
		则依然满足$$x_{n-1} < (x_n - x_1)+ \Sigma^{n-2}_{i=2}x_i$$
	综上所述可知，所有满足我们的前置条件的电池组都能化归到n=3的情况然后用完，
	而不满足的都用不完（这个之前已经讨论过了）证毕
### 结果
$$
\text{Rank all as }x_1, x_2, ..., x_n \text{ Then, }$$$$
T_{max} = \begin{cases} 
\frac{1}{2}x_n + \Sigma_{i=1}^{n-1}x_i&\text{ if } x_n \le \Sigma^{n-1}_{i=1}x_i\\
\frac{1}{2}\Sigma^n_{i=1}x_i&\text{ if } x_n > \Sigma^{n-1}_{i=1}x_i
\end{cases}
$$
