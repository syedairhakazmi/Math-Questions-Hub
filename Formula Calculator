// ============================================================================
// Name        : Formula Calculator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
#include <math.h>
using namespace std;

int main () {
	float i, a, b, c;
	float u = 1.234, p = 3.334;
	
	// Input 'i' to calculate the formula
	cout << "Enter value of i to calculate the formula: " << endl
	     << "Note positive values shall be considered only" << endl;
	cin >> i;
	
	// Ensure positive values only by considering the absolute value
	if(i < 0)
	{
		i = -i;
	}
	
	// Calculations
	a = (i*i*i);
	a = sqrt(a);
	a = u*a;
	a = a*((i*i)-1);
	a = sqrt(a);
	b = (p*i) - 2;
	b = sqrt(b);
	b = b + (sqrt((p*i) - 1));
	
	c = a/b;
	
	// Output the result
	cout << "The result is: " << c << endl;
	
	return 0;
}
