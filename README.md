#include<iostream>
using namespace std;
void main()
{
	int num1, num2, num3;
	cout << "pls enter num1";
	cin >> num1;
	cout << "pls enter num2";
	cin >> num2;
	cout << "plz enter num3";
	cin >> num3;
	int max_num = num1;

	if (num2 > max_num)
		max_num = num2;

	if (num3 > max_num)
		max_num = num3;

	cout << "max_num:" << max_num;

		
	
	
}
