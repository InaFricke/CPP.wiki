#include <iostream>

using namespace std;


int main() {
  int y;
  int x;
  int sum;

  cin>>y >>x;

  sum = y + x;
  cout << "SOMA = " << sum << endl;
    return 0;
}


***
#include <iostream>

using namespace std;


int main() {
  int y;
  int x;
  int product;

  cin>>y >>x;

  product = y * x;
  cout << "PROD = " << product << endl;
    return 0;
}

***

#include <iostream>
#include <iomanip>

using namespace std;


int main() {
  double a;
  double b;
  double weight;

cin >> a >> b;

weight = ((b * 7.5) + (a *3.5)) / (3.5 + 7.5);

cout << setprecision(5)<< fixed<< "MEDIA = " <<weight <<endl; // makes the output have a fixed number of decimal points

    return 0;
}