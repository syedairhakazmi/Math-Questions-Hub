// ============================================================================
// Name        : Josephus's Problem Solver
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
  int numOfPeople, steps;
  
  // Input number of people 
  cout << "Enter the number of people (n): ";
  cin >> numOfPeople;
  
  // Input Validation
  while(numOfPeople < 1) {
    cout << endl << "Invalid Input." << endl
         << "Enter the number of people (Ensure to enter a positive number) : ";
    cin >> numOfPeople;
  }
  
  // Input number of steps
  cout << "Enter the step (k): ";
  cin >> steps;
  
  // Input Validation
  while(steps < 1) {
    cout << endl << "Invalid Input." << endl
         << "Enter the step (Ensure to enter a positive number) : ";
    cin >> steps;
  }
  
  int i = 1, positionOfLastP = 0;
  
  // Checking the position of last person
  while(i <= numOfPeople) {
    positionOfLastP = (positionOfLastP + steps) % i;
    i++;
  }
  positionOfLastP++;
  
  cout << "The last person is standing at position: " << positionOfLastP << endl;

  return 0;
}
