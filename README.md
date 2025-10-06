# my-first-cpp-sum-program
This repository contains a basic C++ program that adds two user-input integers and displays the result. It's part of my journey to learn and practice fundamental C++ programming concepts.

#include <iostream>
using namespace std;

int main() {
    int a;
    int b;
    cout<< "input number a= ";
    cin>> a;
    cout<< "input number b= ";
    cin>> b;
    
    int sum = a+b ;
    cout<< sum << endl;
    return 0;
}
