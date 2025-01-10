// ============================================================================
// Name        : Maclaurin Sine Aprroximation
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;
  
int main () {
  int n;
  float x;
  
  // Input x
  cout << "Enter value of x: ";
  cin >> x;
  
  // Input validation for x
  while(x < 0) {
    cout << endl << "Invalid Entry"
         << "Enter positive value of x: ";
    cin >> x;
  }
  
  // Input number of terms
  cout << endl << "Enter the number of terms to use in the maclaurin series: ";
  cin >> n;
  
  // Input validation for n
  while(n < 0) {
    cout << endl << "Invalid Entry"
         << "Enter positive value of n: ";
    cin >> n;
  }
  
  int fact, subtraction = -1;
  float sum = 0, power;

  for(int i = 1; i <= n; i+=2) {
    power = 1;
    fact = 1;
        // Calculate power and factorial
        for(int j = 1; j <= i; j++) {
            power = power * x;
            fact = fact * j;
        }
    // Solve for the maclaurin series
    subtraction = -1 * subtraction;
    sum = sum + (subtraction * power / fact);
  }

  cout << "sin(" << x << ")" << " = " << sum;
  
  return 0;
}
