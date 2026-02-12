#include <iostream>
using namespace std;

class Price {
private:
    int dollars;
    int cents;

public:
    Price(int d = 0, int c = 0) {
        dollars = d;
        cents = c;
        
        if (cents >= 100) {
            dollars += cents / 100;
            cents = cents % 100;
        }
    }

    int getDollars() const {
        return dollars;
    }

    int getCents() const {
        return cents;
    }
};
int getPriceInCents(Price p) {
    return p.getDollars() * 100 + p.getCents();
}
Price convertCentsToPrice(int totalCents) {
    int dollars = totalCents / 100;
    int cents = totalCents % 100;
    return Price(dollars, cents);
}
Price applyDiscount(Price p, int discountPercent) {
    int totalCents = getPriceInCents(p);

    int discountAmount = totalCents * discountPercent / 100;
    int newTotal = totalCents - discountAmount;

    return convertCentsToPrice(newTotal);
}
int main() {
    Price item(25, 50);   

    cout << "Original price: "
         << item.getDollars() << "$ "
         << item.getCents() << "c" << endl;

    Price discounted = applyDiscount(item, 10); 

    cout << "After 10% discount: "
         << discounted.getDollars() << "$ "
         << discounted.getCents() << "c" << endl;

    return 0;
}

