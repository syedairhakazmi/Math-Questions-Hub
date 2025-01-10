// ============================================================================
// Name        : Crypto Currency Profit maximizer
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
#include <math.h>
using namespace std;

int main() {
  int size = 60;
  cout << endl << "Bitcoin prices: ";
  // Generate random bitcoin prices between -10 and 10
  int arr[size];
  srand(time(0));
  for(int i = 0; i < size; i++) {
    arr[i] = -10 + (rand() % 21);
    cout << arr[i] << " ";
  }
  
  cout << endl;
  
  // Find optimal window size
    int maxProfit = 0;
    int startIndex, endIndex;

    for (int i = 0; i < size; ++i) {
        for (int j = i; j < size; ++j) {
            int profit = 0;
            for (int k = i; k <= j; ++k) {
                profit += arr[k];
            }

            // if current window is more profitable, update it
            if (profit > maxProfit) {
                maxProfit = profit;
                startIndex = i;
                endIndex = j;
            }
        }
    }
  
    // Output the results
    cout << endl << "Max Profit: " << maxProfit << endl 
         << "Max Profit Window [" << startIndex << " , "
         << endIndex << "]" << endl << "Start Index: "
         << startIndex << endl << "Last Index: " 
         << endIndex << endl;
         
  return 0;
}
