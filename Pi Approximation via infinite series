// ============================================================================
// Name        : Pi Approximation via infinite series
// Author      : Irha Azhar Kazmi
// Version     :
// Copyright   : Your copyright notice
// Description : Hello World in C, Ansi-style
// ============================================================================

#include <iostream>
#include <iomanip>
using namespace std;

int main () {
    constexpr double THRESHOLD = 0.000001;
    double sum = 0.0;
    int denom = 1;
    int sign = 1;

    while (true) {
        double approx = 1.0 / (2 * denom - 1);
        if (approx < THRESHOLD) {
            break;
        }

        sum += sign * approx;
        sign = -sign;  // Alternate between adding and subtracting

        denom++;
    }

    double piApprox = 4 * sum;
    
    cout << "Pi is approximately " << setprecision(16) 
         << piApprox << endl;

    return 0;
}
