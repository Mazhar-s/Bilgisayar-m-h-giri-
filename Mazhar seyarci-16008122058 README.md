/hesap makinesi 
#include <iostream>
using namespace std;

int main() {
    int a, b;
    char islem;

    cout << "Birinci sayiyi gir: ";
    cin >> a;
    cout << "Islem sec (+ - * /): ";
    cin >> islem;
    cout << "Ikinci sayiyi gir: ";
    cin >> b;

    if (islem == '+')
        cout << "Sonuc: " << a + b;
    else if (islem == '-')
        cout << "Sonuc: " << a - b;
    else if (islem == '*')
        cout << "Sonuc: " << a * b;
    else if (islem == '/')
        cout << "Sonuc: " << a / b;
    else
        cout << "Gecersiz islem!";

    return 0;
}
