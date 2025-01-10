// ============================================================================
// Name        : Prime Spiral Generator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
#include <iomanip>
using namespace std;

int main () {
  int number;
  
  // Input number
  cout << "Enter a number to generate a prime spiral: ";
  cin >> number;
  
  // Input Validation
  while(number < 1) {
         cout << "Invalid entry." << endl
              << "Enter a positive number to generate a prime spiral: " << endl;
          cin >> number;
  }

  int square = number * number;
  int i, j;
 
  // Print the grid
  for( i = 1; i <= square; i++) {
       if(i % number-1 == 0){
           if(i!=1){
              cout << "   |" << endl;
           }
           cout<< setfill(' ') << setw(number-1) << "|" 
               << setfill('-') << setw(square+5) << "|" << endl;
        }
      
       // Check if the number is prime or not
       for(j = 2; j < i; j++)
       {
           if(i % j == 0)
               break;
       }
      
       if(i == j)
           cout << setfill(' ') << setw(number+1) << "| P";
       else
           cout << setfill(' ') << setw(number+1) << "| .";
   }
        cout << endl << setfill(' ') << setw(number-1) << "." 
             << setfill('-') << setw(square+5) << "-" << endl;
       
  return 0;
}
