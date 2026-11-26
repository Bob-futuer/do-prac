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




