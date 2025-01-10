// ============================================================================
// Name        : Matrix Sum Sub-Array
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
    for (int i = 0; i < arraySize; i++) {
        cin >> arr[i];
    }
  
    int windowSize = 3, currentSum, startIndex = 0, maxSum = 0;
    // Calculate the window that generates the 
    // maximum sum and its starting index
    for (int i = 0; i < arraySize - windowSize + 1; i++) {
        currentSum = arr[i] + arr[i + 1] + arr[i + 2];
        if (maxSum < currentSum) {
            maxSum = currentSum;
            startIndex = i; 
        }
    }
    // Display the maximum sum subarray
    cout << endl << "Maximum Sum Subarray: [";
    for (int i = startIndex; i < startIndex + windowSize; ++i) {
        cout << arr[i];
        if (i < startIndex + windowSize - 1)
            cout << ", ";
    }
  
    // Display the sum, start and end indexes
    cout << "] " << endl << "Sum: " << maxSum 
         << endl << "Start Index: " << startIndex 
         << ", End Index: " << startIndex + windowSize - 1 
         << endl;
    cout << endl;
    
    return 0;
}
