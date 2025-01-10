// ============================================================================
// Name        : Checking balanced brackets in an expression
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

// Function to search for opening bracket
char openingBracket (char closingBracket) {
    switch (closingBracket) {
        case ')':
            return '(';
        case ']':
            return '[';
        case '}':
            return '{';
        default:
            return '\0';
    }
}

// Function to find matching bracket
bool findBracket (const string& str, int& index, char bracket) {
    // Base condition 
    if (index == str.length()) {
        return bracket == '\0';
    }    
    // Recursive case
    else {
        char ch = str[index];
        
        // Check for the opening bracket
        if (ch == '(' || ch == '[' || ch == '{') {
              index++;
              if (!findBracket (str, index, ch)) {
                  return false;
              }
        // Look for closing bracket      
        } else if (ch == ')' || ch == ']' || ch == '}') {
              if (bracket == '\0' || bracket != openingBracket (ch)) {
                  return false;
              }
              index++;
              return true;
        } else {
              index++;
        }
    }
    
    return findBracket (str, index, bracket);
}

// Function to check if the expression is balanced or not
bool isBalanced (const string& str) {
    int index = 0;
    return findBracket (str, index, '\0');
}

int main () {
    //Input the expression 
    string str;
    cout << endl << "Enter an expression: ";
    getline (cin, str);
    
    cout << endl;
    
    // Check if the expression is balanced or not
    if (isBalanced (str)) {
        cout << "The Expression is balanced. " << endl;
    } else {
        cout << "The Expression is not balanced. " << endl;
    }  
    cout << endl;
    
    return 0;
}
