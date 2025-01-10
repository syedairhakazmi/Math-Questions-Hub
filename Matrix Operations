// ============================================================================
// Name        : Matrix Operations
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int size;
    // Input size of the matrix
    cout << endl << "Enter the size of the square matrix: ";
    cin >> size;

    // Input Validation
    while (size <= 0) {
        cout << endl << "Enter a positive size of the matrix: ";
        cin >> size;
    }

    // Input elements of the matrix
    int arr[size][size];
    cout << endl << "Enter the elements of the matrix:" << endl;
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            cout << "Enter element at position (" << i << ", " << j << "): ";
            cin >> arr[i][j];
        }
    }

    // Display the matrix
    cout << endl << "Matrix is: " << endl;
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            if (arr[i][j] < 10 && arr[i][j] >= 0)  
                cout << "0" << arr[i][j] << " ";
            else
                cout << arr[i][j] << " ";
        }
        cout << endl;
    }

    // Display left diagonal elements
    cout << endl << "Left Diagonal Elements: ";
    for (int i = 0; i < size; ++i) {
        cout << arr[i][i] << " ";
    }
    cout << endl;

    // Display right diagonal elements
    cout << endl << "Right Diagonal Elements: ";
    for (int i = 0; i < size; ++i) {
        cout << arr[i][size - i - 1] << " ";
    }
    cout << endl;

    // If the size is odd, calculate sums of the middle row and column
    if (size % 2 == 1) {
        int mid = size / 2;

        // Display sum of middle row elements
        int sumRow = 0;
        for (int i = 0; i < size; ++i) {
            sumRow += arr[mid][i];
        }
        cout << endl << "Sum of Middle Row elements is: " << sumRow << endl;

        // Display sum of middle column elements
        int sumCol = 0;
        for (int i = 0; i < size; ++i) {
            sumCol += arr[i][mid];
        }
        cout << "Sum of Middle Column elements is: " << sumCol << endl;
    } else {
        cout << endl << "The matrix is even-sized; no middle row or column to sum." << endl;
    }
    cout << endl;

    return 0;
}
