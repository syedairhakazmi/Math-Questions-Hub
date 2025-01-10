// ============================================================================
// Name        : Find Sum Pairs
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int arraySize;
    // Input size of array
    cout << endl << "Enter the size of your array: ";
    cin >> arraySize;
    // Input Validation
    while (arraySize <= 0) {
        cout << endl << "Enter a positive size of array: ";
        cin >> arraySize;
    }
    
    int arr[arraySize];
    cout << "Enter the elements for your array: ";
    // Input elements of the array
    for (int i = 0; i < arraySize; ++i) {
        cin >> arr[i];
    }
    
    // Input the target sum
    int targetSum;
    cout << endl << "Enter a specific number to find pairs with this sum: ";
    cin >> targetSum;
    
    // Display the original array
    cout << endl << "Original array: ";
    for (int i = 0; i < arraySize; ++i) {
        cout << arr[i] << " ";
    }
  
    cout << endl << endl;
    
    cout << "Array pairs whose sum equals " << targetSum << " are:";
    int pairCount = 0;
    bool foundPairs = false;
    
    // Check for pairs whose sum equals the target sum
    for (int i = 0; i < arraySize; ++i) {
        for (int j = i + 1; j < arraySize; ++j) {
            if ((arr[i] + arr[j]) == targetSum) {
                ++pairCount;
                cout << endl << "\t" << arr[i] << " , " << arr[j];
                foundPairs = true;
            }
        }
    }
    
    if (!foundPairs) {
        cout << "NONE.";
    }
  
    // Output the number of pairs
    cout << endl << endl << "Number of pairs with sum equal to " << targetSum 
         << " : " << pairCount << endl << endl;
    
    return 0;
}
