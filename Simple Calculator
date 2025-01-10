// ============================================================================
// Name        : Simple Calculator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Simple calculator program in C++
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    float num1, num2;
    char op;

    // Prompt the user to enter the first number
    cout << endl << "Enter first number: ";
    cin >> num1;

    // Prompt the user to enter the second number
    cout << "Enter second number: ";
    cin >> num2;

    // Prompt the user to enter the operation
    cout << "Enter the operation to perform (i.e., '+', '-', '*', '/'): ";
    cin >> op;

    cout << endl;
    // Perform the operation based on user input
    switch (op) {
        case '+':
            cout << "\t" << num1 << " + " << num2 << " = " << num1 + num2 << endl;
            break;    
        case '-':
            cout << "\t" << num1 << " - " << num2 << " = " << num1 - num2 << endl;
            break;
        case '*':
            cout << "\t" << num1 << " * " << num2 << " = " << num1 * num2 << endl;
            break;
        case '/':
            // Input Validation: Ensure the denominator is not zero for division
            while (num2 == 0) {
                cout << endl << "For Division, the second number can't be zero." << endl
                     << "Please enter the second number again: ";
                cin >> num2;
            }
            // Display the result of division
            cout << "\t" << num1 << " / " << num2 << " = " << num1 / num2 << endl;
            break;
        default:
            cout << "Invalid Operator" << endl;    
    }
    cout << endl;
    
    return 0;
}
