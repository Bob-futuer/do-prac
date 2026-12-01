Complete the code to print: "Hello World"

#include <iostream>
using namespace std;

int main()
{
cout << "Hello World" << endl;

    return 0;
}

Given three lines that print the values of a, b, and c. comment out the line that prints the value of b.

#include <iostream>
using namespace std;

int main()
{
int a = 0, b = 0, c = 0;

    cin >> a ;
    cin >> b ;
    cin >> c ;
    
    cout << a << endl;
    //cout << b << endl;
    cout << c << endl;
    
    return 0;
}

Given two strings a and b, print them on the same line with a single space between them. Print a newline after the output.

#include <string>
using namespace std;

int main()
{
string a = "Hello";
string b = "World";

    cin >> a;
    cin >> b;
    
    cout << a << " " << b << endl;
    
    return 0;

}

You need to print "GeeksForGeeks". The statement should be with double quotes as shown.

#include <iostream>
#include <string>
using namespace std;

int main()
{
string str = "\"GeeksForGeeks\"";

    cout <<  str <<  endl;
    
    return 0;
}

Given two strings s1 and s2, and a separator symbol separator, print s1 and s2 with separator between them, followed by a new line.

#include <iostream>
#include <string>
using namespace std;

int main()
{
string str1 = "";
string str2 = "";
string str3 = "";

    cin >> str1;
    cin >> str2;
    cin >> str3;
    
    cout << str1 << str3 << str2 << endl;
    
    return 0;
}

There is a string  "Geeks for Geeks", print each word on a separate line.

#include <iostream>
#include <string>
using namespace std;

int main()
{
string str1 = "Geeks";
string str2 = "for";
string str3 = "Geeks";

    cout << str1 << endl;
    cout << str2 << endl;
    cout << str3 << endl;
    
    return 0;
}

You need to perform three separate tasks based on the given input:

1、String Input and Print: Read a string s (which may contain spaces) and print it as it is.

2、Integer Input and Print: Read an integer n and print it without any change.

3、Float Input and floor Print: Read a floating-point number as input, take its floor value, and print as an integer.

#include <iostream>
#include <string>
using namespace std;

int main()
{
string s = "";
int n = 0;
float f = 0.0f;

    getline(cin, s);
    cin >> n;
    cin >> f;
    
    cout << s << endl;
    cout << n << endl;
    cout << int(f) << endl;
    
    return 0;


}

Given an input string s that may contain multiple words separated by spaces, read the entire line of input and print it as it is.

#include <iostream>
#include <string>
using namespace std;

int main()
{
string s = "";

    getline(cin,s);
    
    cout << s << endl;
    
    return 0;
}

Take a boolean value a as an input. The program should display its numeric representation:

1 for "true"

0 for "false"

#include <iostream>
using namespace std;

int main()
{
bool a = false;
string s;

    cin >> s;
    
    if (s == "true")
    {
        a = true;
    } else
    {
        a = false;
    }
    
    cout << a << endl;
    
    return 0;
}

Taking input of a string containing multiple words requires reading the entire line. When an integer input using cin is followed by a line input using getline(), the newline character \n left in the input buffer causes getline() to read an empty line. This issue is resolved using cin.ignore().

Read three inputs in the following order:

A multi-word string a.

An integer b. 

Another multi-word string c.

Print the variables in the exact same order as they are received.

#include <iostream>
#include <string>
using namespace std;

int main()
{
string s = "";
int b = 0;
string c = "";

    getline(cin, s);
    cin >> b;
    cin.ignore();
    getline(cin, c);
    
    cout << s << endl;
    cout << b << endl;
    cout << c << endl;
    
    return 0;
}

Given a program template, declare four variables named a, b, c, and d with the data types int, float, double, and long long respectively inside the required scope.

#include <iostream>
#include <typeinfo>
using namespace std;

int main() {

    // Code here to declare the variables
    int a =0;
    float b = 0.0f;
    double c = 0.0;
    long long d = 0;

    // Variables declaration checking (Please do not change)
    if ((typeid(a) == typeid(int)) and (typeid(b) == typeid(float)) and
        (typeid(c) == typeid(double)) and (typeid(d) == typeid(long long)))
        cout << "verified\n";

    return 0;
}

Given a double value d, typecast it to an integer value and print it.

#include <iostream>
using namespace std;

int main()
{
float num1 = 0.0f;

    cin >> num1;
    
    cout << int(num1) << endl;
    
    return 0;
}

There are times when your answer is a floating point that contains undesired amount of digits after decimal.

Here, we'll learn how to get a precise answer out of a floating number. You are given two floating numbers a and b.

You need to print the value of a/b rounded to exactly 3 decimal places.

You may use library precision methods.

You need to print the result (return type is void) without any spaces around it.

class Solution {
public:
void precise(float a, float b) {
// code here

        float con = a/b;
        
        printf("%.3f\n", con);
    }
};

Given one integer a, float b and  long c variable. Add values of these variables and store the result into an auto variable ans.

#include <iostream>
using namespace std;

int main() {
int a;
float b;
long c;
cin >> a >> b >> c;

    // code here
    float ans = 0.0f;
    
    ans = a + b + c;

    // printing the ans
    cout << ans << endl;
    return 0;
}

There are times when your answer is a double data type and you want to show the same in scientific format. You need to take a double data type variable as  a and output its value in scientific format upto 4 precision.

#include <iostream>
using namespace std;

int main() {
// code here
double a = 0.0;

    cin >> a;
    
    printf("%.4e\n", a);

    return 0;
}