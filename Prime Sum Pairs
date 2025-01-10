// ============================================================================
// Name        : Prime Sum Pairs
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int number, j, complementaryNumber;
    // Input from user
    cout << endl << "Enter a number: ";
    cin >> number;
    // Input validation
    while (number < 0) {
        cout << "Invalid Input. Enter a positive number: ";
        cin >> number;
    }
    int half = number / 2;
    // Calculation
    for (int i = 1; i <= half; i++) {
        cout << endl;
        for (j = 2; j < i; j++) {
            if (i % j == 0)
                break;
        }
        if (i == j) {
            complementaryNumber = number - i;
            if (complementaryNumber < 10) {
                cout << number << " = " << i << " + " << "0" << complementaryNumber; 
            } else {
                cout << number << " = " << i << " + " << complementaryNumber; 
            }
            for (j = 2; j < complementaryNumber; j++) {
                if (complementaryNumber % j == 0)
                    break;
            }
            if (j == complementaryNumber) {
                cout << "  -->" << " Both are prime"; 
            } else {
                cout << "  --> " << i << " is prime but " << complementaryNumber << " is not" ; 
            }
         } else {
            if (i == number - i) {
                break;
            } else if (number - i < 10) {
                cout << number << " = " << i << " + " << "0" << number - i
                     << "  -->" << " Both are not prime"; 
            } else {
                cout << number << " = " << i << " + " << number - i
               << "  -->" << " Both are not prime"; 
            }
         }
    }
    cout << endl << endl;
    
    return 0;
}
