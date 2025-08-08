// ============================================================================
// Name        : Multiplication Table
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int num;         
    int tableNum;    
    int table = 1;   

    // Input from user
    cout << endl << "Enter a number to display its table: ";
    cin >> num;
    cout << "Till what number you want " << num << "'s table to be displayed: ";
    cin >> tableNum;

    // Input Validation
    while (tableNum <= 0) {
        cout << endl << "The number you want " << num << "'s table to be displayed can't be negative or zero."
             << endl << "Kindly enter again: ";
        cin >> tableNum;
    }
    cout << endl;

    // Display Multiplication Table
    while (table <= tableNum) {
        // Print formatted output
        cout << "\t" << num << " * ";
        if (table < 10) {
            cout << "0" << table << " = ";
        } else {
            cout << table << " = ";
        }

        // Print result with leading zero if necessary
        int result = num * table;
        if (result < 10) {
            cout << "0" << result << endl;
        } else {
            cout << result << endl;
        }

        table++;
    } 

    cout << endl;
    return 0;
}
