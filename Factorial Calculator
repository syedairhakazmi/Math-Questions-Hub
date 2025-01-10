// ============================================================================
// Name        : Factorial Calculator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    label:
    int fact = 1, number;
    // Input from user
    cout << endl << "Enter a positive integer: ";
    cin >> number;
    int temp = number;
    // Input Validation
    if (number < 0) {
        cout << "Invalid Entry! Factorial of a negative number does not exist." << endl;
        goto label;
    }
    // Calculate factorial
    while (number > 0) {
        fact = fact * number;
        number--;
    }
    // Display result
    cout << "\t" << temp << "! = " << fact << endl;
    cout << endl;
    
    return 0;
}
