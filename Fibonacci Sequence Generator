// ============================================================================
// Name        : Fibonacci Sequence Generator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int num;
    // Input number from user
    cout << endl << "Enter a number: ";
    cin >> num;
    // Input Validation
    while (num < 0) {
        cout << endl << "Enter a positive number: ";
        cin >> num;
    }
    // Check if the number equals 0 or 1
    if (num == 0 || num == 1) {
        cout << "\t The Fibonacci sequence for " << num << " is: " << num << endl;
    } else if (num > 1) {
        int currentfibNum = 0;
        int nextfibNum = 1;
        int sum;
        bool isfibNum = false;

        // Check if the number is a Fibonacci number
        for (int i = 1; currentfibNum <= num; i++) {
            if (num == currentfibNum) {
                isfibNum = true;
                break;
            }
            sum = currentfibNum + nextfibNum; 
            currentfibNum = nextfibNum;
            nextfibNum = sum;
        }
        
        if (isfibNum) {
            cout << "\t Fibonacci sequence up to " << num << " is: "; 
            currentfibNum = 0;
            nextfibNum = 1;
            while (currentfibNum <= num) {
                cout << currentfibNum;
                if (currentfibNum < num) {
                    cout << ", ";
                }
                sum = currentfibNum + nextfibNum; 
                currentfibNum = nextfibNum;
                nextfibNum = sum;
            }
        } else {
            cout << "\t " << num << " is not a Fibonacci number." << endl;
        }
    }
    cout << endl << endl;
     
    return 0;
}
