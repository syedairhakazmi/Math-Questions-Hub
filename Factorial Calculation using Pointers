// ============================================================================
// Name        : Factorial Calculation using Pointers
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int num, fact = 1, *p1, *p2;
    // Input the number for factorial calculation
    cout << endl << "Enter a number for its factorial: ";
    cin >> num;
    p1 = &num;
    p2 = &fact;
    // Calculate factorial
    for (int i = 1; i <= num; i++) {
      *p2 = (*p2) * i; }
    // Display the factorial of the number  
    cout << endl << "Factorial of " << num << " is: " << *p2;
    cout << endl << endl;
    
  return 0;
}
