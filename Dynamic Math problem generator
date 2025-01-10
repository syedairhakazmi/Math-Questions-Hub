// ============================================================================
// Name        : Dynamic Math problem generator
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
#include <time.h>
#include <iomanip>
using namespace std;

int main () { 
	// Math Exercise Generator
	char op, answer;
	short int maximumValue, range1, range2, result;
	
	// Input operator
	cout << "For which operation exercise should be generated? "<< endl
	     << "The Possibilities are: " << endl
	     << "\t Addition (+)" << endl 
	     << "\t Subtraction (-)" << endl
	     << "\t Multiplication (*)" << endl
	     << "\t Division (/)" << endl;
	cin >> op;
	
	// Input Validation for operator
	if(op == '+' || op == '-' || op == '*' || op == '/') {
		cout << "Operator Selected is: "<< op << endl;
	}
	
	else {
		cout << "Invalid Operator Entered"<<endl;
		cout << "For which operation exercise should be generated? "<< endl
	 	     << "The Possibilities are: " << endl
	    	     << "\t Addition (+)" << endl 
	    	     << "\t Subtraction (-)" << endl
	    	     << "\t Multiplication (*)" << endl
	    	     << "\t Division (/)" << endl;
		cin >> op;
	}
	
	cout << "What is the maximum value for the input values of the exercise?" << endl;
	cin >> maximumValue;
	
	cout << "Are negative values allowed in this exercise? " << endl
	     << "For yes type Y and for no type N " << endl;
	cin >> answer;
	
	// Input Validation for answer
	if(answer == 'Y' || answer == 'N') {
		answer = answer;
	}
	
	else {
		cout << "Invalid choice for allowing negative values. " << endl;
		cout << "For yes type Y and for no type N " << endl;
		cin >> answer;
	}
	
    	if(answer == 'N') {
      	  range1 = 0;
      	  range2 = maximumValue;
        }
        
        else {
          range1 = maximumValue * (-1);
     	  range2 = maximumValue;
        }				
     
    	int ans=0;
   	int numb1,numb2;
   	
   	if(op == '-' && answer == 'N') {
        	numb1 = (rand() % (range2-range1+1)) + range1;     
       		range2 = numb1;                               
        	numb2 = (rand()%(range2-range1+1)) + range1;
        	ans = numb1 - numb2;
    	}
    
    	else {                                         
        	numb1 = (rand() % (range2-range1+1)) + range1;              
         	numb2 = (rand() % (range2-range1+1)) + range1;             
         
          if(op == '+') {
             	ans = numb1 + numb2;
          }
         
          if(op == '-') {
                ans = numb1 - numb2;
          }
          
          if(op == '*') {
                ans = numb1 * numb2;
          }
          
          if(op == '/') {
                ans = numb1 / numb2;
          }
        }
    
	  cout << endl << "\t EXERCISE \t" << endl << endl
	       << "Solve the question given below" << endl
	       << "(" << numb1 << ") " << op << " (" << numb2 << ")" << " = _____ " << endl
	       << "Enter your answer: " << endl;
	  int ans1;
	  cin >> ans1;
	  
	  // Result
	  // Checking with actual number
	  if(ans == ans1) {
		cout << "Correct Answer" << endl
		     << "CONGRATULATIONS!" << endl;
	  }
	  
	  else {
		cout << "OOPS! Wrong Answer" << endl
		     << "Better Luck Next Time" << endl;
	  }
	  
	return 0;
}	
	
