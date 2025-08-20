#include<iostream>
using namespace std;
void BinarySearch(int arr[50], int m,int s, int e){
    while(s<=e){
        int mid=(s+e)/2;
        if(arr[mid]==m){
            cout<<"the required number has been found at "<<mid+1<<" position";
            break;
        }
        else if(arr[mid]>m){
            e=mid-1;
        }
        else{
            s=mid+1;
        }
    }
}
int main(){
    int arr[50];
    int m, s=0,e,n;
    char choice;
    cout<<"enter number of elements you want in array?\n";
    cin>>n;
    e=n;
    cout<<"enter "<<n<<" elements\n";
    for(int i=0;i<n;i++){
        cin>>arr[i];
    }
    cout<<"do you wish to perform binary search?(y/n)\n";
    cin>>choice;
    if(choice=='y'){
  cout<<"what number do you wish to find?\n";
        cin>>m;
        BinarySearch(arr,m,s,e);
    }
    else{
        cout<<"program ended";
    }
    return 0;
} assignemnet 2 q 1





#include<iostream>
using namespace std;
int main(){
    int arr[]={64,34,25,12,22,11,90}, i,j;
    int n=7, temp;
    cout<<"Unsorted array is:\n";
    for(i=0;i<n;i++){
     cout<<arr[i]<<endl;   
    }
    for(i=0;i<n;i++){
        for(j=0;j<n;j++){
            if(arr[j]>arr[j+1]){
              temp=arr[j];
              arr[j]=arr[j+1];
              arr[j+1]=temp;
            }
        }
    }
    cout<<"The sorted array is:\n";
     for(i=0;i<n;i++){
     cout<<arr[i]<<endl;   
    }
} assignemnet 2 q 2






#include <iostream>
using namespace std;
int main() {
    int arr[] = {20, 25, 30, 40, 45, 60};
    int n = sizeof(arr) / sizeof(arr[0]);
    int d = 5;
    cout << "Missing numbers are:\n";
    for (int i=0;i<n-1;i++) {
        int gap=arr[i+1]-arr[i]; 
        if (gap>d){
            int m=(gap/d)-1; 
            for (int j = 1; j <= m; j++) {
                cout << arr[i] + j * d << " ";
            }
        }
    }
    return 0;
} assignemnet 2 q 3





#include<iostream>
#include<string>
using namespace std;

int main()
{
    string str1 = "Pallav ";
    string str2 = "Nirola";

    str1 += str2;

    cout << "Concatenated string: " << str1 << endl;

    return 0;
}  assignemnet 2 q 4 I approach





#include <iostream>
#include <string>
using namespace std;

int main() {
    string s;
    cout << "Enter a string: ";
    getline(cin, s);

    int n = s.size();

    for (int i = 0; i < n / 2; i++) {
        char temp = s[i];
        s[i] = s[n - 1 - i];
        s[n - 1 - i] = temp;
    }

    cout << "Reversed string: " << s << endl;

    return 0;
} assignemnet 2 q 4 II general approach





#include <iostream>
#include <string>
using namespace std;

int main() {
    string s;
    cout << "Enter a string: ";
    getline(cin, s);

    string result = "";  // empty string to build output

    for (int i = 0; i < (int)s.size(); i++) {
        char c = s[i];
        if (c != 'a' && c != 'e' && c != 'i' && c != 'o' && c != 'u' &&
            c != 'A' && c != 'E' && c != 'I' && c != 'O' && c != 'U') {
            result += c;  // append non-vowel characters
        }
    }

    cout << "String without vowels: " << result << endl;

    return 0;
} assignemnet 2 q 4 III general approach 





#include <iostream>
#include <string>
using namespace std;

int main() {
    string s;
    cout << "Enter a string: ";
    getline(cin, s);

    int n = s.size();

    //bubble sort
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - 1 - i; j++) {
            if (s[j] > s[j + 1]) {
                char temp = s[j];
                s[j] = s[j + 1];
                s[j + 1] = temp;
            } 
        }
    }

    cout << "Sorted string: " << s << endl;

    return 0;
}assignemnet 2 q 4 IIII general approach





#include <iostream>
using namespace std;

int main() {
    char ch;
    cout << "Enter an uppercase character: ";
    cin >> ch;

    if (ch >= 'A' && ch <= 'Z') {
        ch = ch + 32;  // ASCII value 
    }

    cout << "Lowercase character: " << ch << endl;

    return 0;
} assignemnet 2 q 4 V general approach



#include <iostream>
using namespace std;

int main() {
    char ch;
    cout << "Enter an uppercase character: ";
    cin >> ch;

    if (ch >= 'A' && ch <= 'Z') {
        ch = ch + 32;  // ASCII value 
    }

    cout << "Lowercase character: " << ch << endl;

    return 0;
} assignemnet 2 q 4 V general approach




#include<iostream>
using namespace std;

int main()
{
    int arr[3][3] = {{1,0,0},{0,1,0},{0,0,1}};
    int brr[3][3] = {{1,0,0},{0,1,0},{0,0,1}};
    int r = 3;
    int c = 3;
    int crr[3][3];

    for(int i=0;i<r;i++)
    {
        for(int j=0;j<c;j++)
        {
            crr[i][j] = 0;

            for (int k = 0; k < 3; k++)
            {
                crr[i][j] += arr[i][k] * brr[k][j];
            }
        }
    }

    cout<<"Multiplication of array: "<<endl;
    for(int i=0;i<r;i++)
    {
        for(int j=0;j<c;j++)
        {
            cout<<crr[i][j]<<" ";
        }
            cout<<endl;
    }
    return 0;
} q6 III part
