# jim-center-management.cpp
#include <iostream>
#include <string>
using namespace std;
class Member{
private:
    int id;
    string name;
    int weight;
    float height;
public:
    void takeinfo(){
    cout<<"enter your id: "<<endl;
    cin>>id;
    cout<<"Enter your name: "<<endl;
    cin>>name;
    cout<<"Enter the weight in Kg: "<<endl;
    cin>>weight;
    cout<<"Enter your height in meter: "<<endl;
    cin>>height;
    }
    void getinfo(){
        cout<<"Id: "<<id<<endl;
    cout<<"Nama: "<<name<<endl;
    cout<<"Weight: "<<weight<<endl;
    cout<<"Height: "<<height<<endl;
    cout<<"BMI: "<<calBMI(*this)<<endl;
    }

    friend float calBMI(Member m);
};
float calBMI(Member m){
return m.weight/(m.height*m.height);
}
int main(){
int n;
cout<<"Enter the number of person: "<<endl;
cin>>n;
Member m[n];
for(int i=0;i<n;i++){
    cout<<i+1<<endl;
    m[i].takeinfo();
}

float mini=calBMI(m[0]);
int lowestindex=0;
for(int i=0;i<n;i++){
        float currentBMI=calBMI(m[i]);
    if(mini>currentBMI){
        mini=currentBMI;
        lowestindex=i;

    }
}
cout<<"person with lowest BMI: "<<endl;
m[lowestindex].getinfo();
return 0;
}
