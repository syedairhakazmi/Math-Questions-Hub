// ============================================================================
// Name        : HCF Calculator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int number1, number2, mod1, mod2, HCF;
    // Input from user
    cout << endl << "Enter first number: ";
    cin >> number1;
    // Input Validation
    while (number1 <= 0) {
        cout << "Enter Positive Number: ";
        cin >> number1;
    }
    cout << "Enter second number: ";
    cin >> number2;
    // Input Validation
    while (number2 <= 0) {
        cout << "Enter Positive Number: ";
        cin >> number2;
    }
    
    int minNum = (number1 < number2) ? number1 : number2;
    HCF = 1;

    for (int i = 1; i <= minNum; i++) {
        if (number1 % i == 0 && number2 % i == 0) {
            HCF = i;
        }
    }  
    cout << endl;
    cout << "H.C.F of " << number1 << " and " << number2 << " is: " << HCF << endl << endl;
  
    return 0;
}
