// ============================================================================
// Name        : Floating Point Division Calculator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
#include <iomanip>
using namespace std;

int main () {
    float num1, num2, result; // Variables to store input numbers and the result
    
    // Prompt the user to input the first floating point number
    cout << endl << "Enter first floating point number: ";
    cin >> num1;
    
    // Prompt the user to input the second floating point number
    cout << "Enter second floating point number: ";
    cin >> num2;
    
    // Input Validation
    // Ensure the second number is not zero to avoid division by zero
    while (num2 == 0) {
        cout << endl << "Second Number can't be zero. Please Enter again: ";
        cin >> num2;
    }
    
    // Perform the division
    result = num1 / num2;
    
    // Display the result with a precision of 3 decimal places
    cout << endl << "\t " << num1 << " / " << num2 << " = " << fixed << setprecision(3) << result << endl;
    cout << endl;
    
    return 0;
}
