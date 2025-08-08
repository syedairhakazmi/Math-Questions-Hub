// ============================================================================
// Name        : Perfect Number Checker
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int number, sum = 0;
    
    // Input from user
    cout << endl << "Enter a positive number: ";
    cin >> number;
    
    // Input Validation
    while (number <= 0) {
        cout << endl << "Number must be positive. Please enter again: ";
        cin >> number;
    }

    // Calculate the sum of proper divisors
    for (int i = 1; i <= number / 2; i++) {
        if (number % i == 0) {
            sum += i;
        }
    }
    
    // Display result
    if (sum == number) {
        cout << number << " is a Perfect Number." << endl;
    } else {
        cout << number << " is not a Perfect Number." << endl;
    }
    cout << endl;
    
    return 0; 
}
