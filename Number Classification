// ============================================================================
// Name        : Number Classification
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int number;           
    int value;            
    int count = 1;       
    int positiveNums = 0; 
    int negNums = 0;     
    int zeros = 0;       

    // Input from user
    cout << endl << "Enter the number of values you want to enter"
         << " to check how many of them are positive, negative, and zeros: ";
    cin >> number;
    
    // Input Validation
    while (number <= 0) {
        cout << endl << "The number of values must be positive." << endl
             << "Please enter a positive number: ";
        cin >> number;
    }

    // Input and Calculate
    while (count <= number) {
        cout << "Enter value " << count << " : ";
        cin >> value;
        if (value > 0) {
            positiveNums++;
        } else if (value < 0) {
            negNums++;
        } else {
            zeros++;
        }
        count++;
    }

    // Display the result
    cout << endl << "Total number of positive numbers entered: " << positiveNums << endl
         << "Total number of negative numbers entered: " << negNums << endl
         << "Total number of zeros entered: " << zeros << endl;
    cout << endl;
    
    return 0;
}
