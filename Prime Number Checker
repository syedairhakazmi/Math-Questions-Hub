// ============================================================================
// Name        : Prime Number Checker
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int number;
    
    // Prompt the user to enter a number to check if it is prime
    cout << endl << "Enter a number to check whether it is prime or not: ";
    cin >> number;
    
    // Input Validation: Ensure the number is positive
    while (number < 0) {
        cout << "Enter a positive number: ";
        cin >> number;
    }
    
    bool isPrime = true;  // Assume the number is prime initially
    
    // Check for factors from 2 up to (but not including) the number
    // If any factor is found, the number is not prime
    for (int i = 2; i < number; i++) {
        if (number % i == 0) {
            isPrime = false;
            break;  // Exit the loop as we found a factor
        }
    }
    
    cout << endl;
    
    // Determine and display whether the number is prime or not
    if (number == 0 || number == 1) {
        cout << "\t" << number << " is Neither Prime nor Composite." << endl;
    } else {
        if (isPrime) {
            cout << "\t" << number << " is a Prime number." << endl; 
        } else {
            cout << "\t" << number << " is Not a Prime number." << endl; 
        }
    }
    
    cout << endl;
    
    return 0;
}
