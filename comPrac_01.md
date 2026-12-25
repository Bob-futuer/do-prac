按顺序分别定义char、int、long、double类型的变量，并用sizeof()依次输出这几个变量在内存中所占用的字节数。

#include <iostream>
using namespace std;

int main()
{
char ch = '0';
int num1 = 0;
long num2 = 0;
double num3 = 0.0;

    cout << sizeof(ch) << endl;
    cout << sizeof(num1) << endl;
    cout << sizeof(num2) << endl;
    cout << sizeof(num3) << endl;
    
    return 0;
}

将浮点数转换为整数类型，要求四舍五入。

#include <iostream>
#include <cmath>
using namespace std;

int main()
{
float num1 = 0.0f;

    cin >> num1;
    
    cout << round(num1) << endl;
    
    return 0;
}

键盘录入两个整数 a 和 b，并对 a 和 b 求和，输出结果。

#include <iostream>
using namespace std;

int main()
{
int a = 0;
int b = 0;

    cin >> a >> b;
    
    int sum = a + b;
    
    cout << sum << endl;
    
    return 0;
}

键盘录入两个整数 a 和 b，获取这两个整数中的较大值，并输出。

#include <iostream>
using namespace std;
int main()
{
int a = 0, b = 0;
cin >> a >> b;
if (a > b)
{
cout << a << endl;
} else
{
cout << b << endl;
}

    return 0;
}

键盘输入两个 int 范围的正整数 a 和 b，范围为[1, 9999]，输出这两个 int 范围的正整数的和，差，积，商，模（若 a > b 则输出 a - b，a / b，a % b 的值反之输出 b - a，b / a，b % a 的值，不考虑小数）

#include <iostream>
using namespace std;

int main()
{
int a = 0, b = 0;
cin >> a >> b;

    int sum = a + b;
    
    cout << sum ;
    
    int diff = a - b;
    if (a >= b)
    {
        cout << " " << diff ;
    } else
    {
        cout << " " << b - a ;
    }
    int acc = a * b;
    cout << " " << acc ;
    double bus = a / b;
    if (a >= b)
    {
        cout << " " << bus ;
    } else
    {
        cout << " " << b / a ;
    }
    int mo = a % b;
    if (a >= b)
    {
        cout << " " << mo ;
    } else
    {
        cout << " " << b % a ;
    }
    return 0;
}

实现交换两个int类型变量的值

#include <iostream>
using namespace std;

int main()
{
int a = 0, b = 0;
cin >> a >> b;

    int c = 0;
    c = a;
    a = b;
    b = c;
    
    cout <<  a;
    cout << " " << b;
    
    return 0;
}

键盘录入三个整数 a、b、c，获取这三个整数中的最大值，并输出。（要求使用三元表达式实现）

#include <iostream>
using namespace std;

int main()
{
int a = 0, b = 0, c = 0;

    cin >> a >> b >> c;
    
    int m = a > b  ?  a  :  b ;
    int max = m > c ? m : c;
    
    cout << max << endl;
    
    return 0;
}

牛牛商场促销活动：
满100 整单打九折；
满500 整单打八折；
满2000 整单打七折；
满5000 整单打六折。
牛阿姨算不清楚自己应该付多少钱，请你帮忙算一下。

#include <iostream>
using namespace std;

int main()
{
int pay = 0;
float pay_me = 0.0f;

    cin >> pay;
    
    if (pay >= 100 && pay < 500)
    {
        pay_me = pay * 0.9;
    } else if (pay >= 500 && pay < 2000)
    {
        pay_me = pay * 0.8;
    } else if (pay >= 2000 && pay < 5000)
    {
        pay_me = pay * 0.7;
    } else
    {
        pay_me = pay * 0.6;
    }
    
    cout << pay_me << endl;
    
    return 0;
}

体重指数（BMI）是世界卫生组织（WHO）推荐国际统一使用的肥胖分型标准，即BMI＝体重／身高2（kg/m2）。小于 18.5 属于"偏瘦"，大于等于 18.5 小于 20.9 属于"苗条"，大于等于 20.9 小于等于 24.9 属于"适中"，超过 24.9 属于"偏胖"。下面由你来编写一段逻辑，输入用户的身高和体重，计算出对应的体重指数，并返回他们的身材状态。

#include <iostream>
using namespace std;

int main()
{
float hei = 0.0f, wei = 0.0f;

    cin >> wei >> hei;
    
    float bmi = wei / (hei * hei);
    
    if (bmi < 18.5)
    {
        cout << "偏瘦" << endl;
    } else if (bmi >= 18.5 && bmi < 20.9)
    {
        cout << "苗条" << endl;
    } else if (bmi >= 20.9 && bmi <= 24.9)
    {
        cout << "适中" << endl;
    } else
    {
        cout << "偏胖" << endl;
    }
    
    return 0;
}

键盘录入一个成绩（整数），判断并输出成绩的等级，如果用户输入成绩不合法（小于0或者大于100）则输出成绩不合法。
 90-100 优秀
 80-89  良
 70-79  中
 60-69  及格
 0-59   差

#include <iostream>
using namespace std;

int main()
{
int score = 0;

    cin >> score;
    
    if (score >= 0 && score < 60)
    {
        cout << "差";
    }
    else if (score >= 60 && score < 70)
    {
        cout << "及格";
    } 
    else if (score >= 70 && score < 80)
    {
        cout << "中";
    }
    else if (score >= 80 && score < 90)
    {
        cout << "良";
    } 
    else if (score >= 90 && score <= 100)
    {
        cout << "优秀";
    } 
    else
    {
        cout << "成绩不合法";
    }
    
    return 0;
}

键盘录入一个月份 month，判断属于哪个季节。（3 - 5 月为春季、6 - 8 月为夏季、9 - 11 月为秋季、12，1，2 月为冬季）

#include <iostream>
using namespace std;

int main()
{
int month = 0;

    cin >> month;
    
    if (month >= 3 && month <= 5)
    {
        cout << "春季";
    }
    else if (month >= 6 && month <= 8)
    {
        cout << "夏季";
    } 
    else if (month >= 9 && month <= 11)
    {
        cout << "秋季";
    }
    else if (month == 12 ||( month <= 2 && month > 0))
    {
        cout << "冬季";
    }
    else
    {
        cout << "不合法";
    }
    
    return 0;
}



1.下列变量说明语句中，正确的是（）
A
char:a b c;
B
char a;b;c;
C
int x;z;
D
int x,z;
选D(正确)

2.
以下代码中，使用位操作交换两个变量的值，哪种情况下会出问题？
void swap(int *a, int *b) {
*a ^= *b;
*b ^= *a;
*a ^= *b;
}
A
当a和b的值相等时
B
当a和b指向同一个地址时
C
当a或b为负数时
D
任何情况下都没问题
选B(正确)

3.
若有int c;，则while(c=getchar());是正确的 C 语句。请问这句话的说法是正确的吗？
A 正确
B 错误
选A(正确)

4.
下列程序的运行结果是PP 10003，请为横线处选择合适的程序（ ）
#include <stdio.h>
#include <string.h>
 
struct STU {
    char name[10];
    int num;
};
 
void f(char _____, int num) {
    struct STU s[2] = {{"SS", 10001}, {"PP", 10002}};
    num = s[1].num;
    strcpy(name, s[1].name);
}
 
main() {
    struct STU s[2] = {{"YY", 10003}, {"LL", 10004}}, *p;
    p = s;
    f(p->name, p->num);
    printf("%s %d\n", p->name, p->num);
}

A
*name
B
name[]
C
name
D
&name
选AD(错误,正确答案为AB)


