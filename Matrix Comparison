// ============================================================================
// Name        : Matrix Comparison
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
using namespace std;

int main () {
    int size;
    // Input size of the matrices
    cout << endl << "Enter the size of the square matrices: ";
    cin >> size;
    // Input Validation
    while (size <= 0) {
        cout << endl << "Enter a positive size of the matrix: ";
        cin >> size;
    }

    // Input elements of the first matrix
    int arr1[size][size];
    cout << endl << "Enter elements of the first matrix:" << endl;
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            cout << "Enter element at position (" << i << ", " << j << "): ";
            cin >> arr1[i][j];
        }
    }

    // Input elements of the second matrix
    int arr2[size][size];
    cout << endl << "Enter elements of the second matrix:" << endl;
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            cout << "Enter element at position (" << i << ", " << j << "): ";
            cin >> arr2[i][j];
        }
    }

    // Display Matrix 1
    cout << endl << "Matrix 1: " << endl << "\t";
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            if (arr1[i][j] < 10 && arr1[i][j] >= 0)
                cout << "0" << arr1[i][j] << " ";
            else 
                cout << arr1[i][j] << " ";
        }
        cout << endl << "\t";
    }

    // Display Matrix 2
    cout << endl << "Matrix 2: " << endl << "\t";
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            if (arr2[i][j] < 10 && arr2[i][j] >= 0)
                cout << "0" << arr2[i][j] << " ";
            else 
                cout << arr2[i][j] << " ";
        }
        cout << endl << "\t";
    }

    // Check if the elements of both matrices are equal or not
    bool isEqual = true;
    for (int i = 0; i < size; i++) {
        for (int j = 0; j < size; j++) {
            if (arr1[i][j] != arr2[i][j]) {
                isEqual = false;
                break; // No need to check further
            }
        }
        if (!isEqual) break; // No need to check further
    }

    if (isEqual) {
        cout << endl << "Matrices are equal." << endl;
    } else {
        cout << endl << "Matrices are not equal." << endl;
    }

    return 0;
}
