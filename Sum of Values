// ============================================================================
// Name        : Sum of Values
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int Sum = 0;

int sum (int *val1, int *val2, int *val3, int *val4, int *val5) {
  // Calculate sum of values
  Sum = *val1 + *val2 + *val3 + *val4 + *val5;
  return Sum; 
}

int main () {
    int val1, val2, val3, val4, val5;
    // Input 5 values
    cout << endl << "Enter five values to find their sum: ";
    cin >> val1 >> val2 >> val3 >> val4 >> val5;
    // Function call
    sum (&val1, &val2, &val3, &val4, &val5);
    // Display the sum of all the values
    cout << endl << "Sum of the numbers is: " << Sum << endl;
    cout << endl;
  
    return 0;
}
