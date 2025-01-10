// ============================================================================
// Name        : Transpose of Matrix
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

    // Display original matrix
    cout << endl << "Original Matrix:" << endl << "\t";
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            if (arr[i][j] < 10 && arr[i][j] >= 0)
                cout << "0" << arr[i][j] << " ";
            else
                cout << arr[i][j] << " ";
        }
        cout << endl << "\t";
    }
    cout << endl;

    // Display transpose of the matrix
    cout << endl << "Transpose of the Matrix:" << endl << "\t";
    for (int i = 0; i < size; ++i) {
        for (int j = 0; j < size; ++j) {
            if (arr[j][i] < 10 && arr[j][i] >= 0)
                cout << "0" << arr[j][i] << " ";
            else
                cout << arr[j][i] << " ";
        }
        cout << endl << "\t";
    }
    cout << endl;

    return 0;
}
