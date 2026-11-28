# lizi


#include <iostream>
#include <string>

using namespace std;

class Person{
    protected: 
    string last_name;
    string first_name;
    int age;

public:
    Person(string ln, string fn, int a){
        last_name=ln;
        first_name=fn;
        age=a;
    }
};

class Lecturer : public Person{
    public:
    int experience;
    int salary;
    string course;

public:
    Lecturer (string ln, string fn, int a, int exp, int sal, string c)
: Person (ln, fn, a){
    experience=exp;
    salary=sal;
    course=c;
}
void display() {
        cout << "\n--- Leqtoris Monacemebi ---" << endl;
        cout << "Last Name: " << last_name << endl;
        cout << "First Name: " << first_name << endl;
        cout << "Age: " << age << endl;
        cout << "Experience: " << experience << endl;
        cout << "Salary: " << salary << endl;
        cout << "Course: " << course << endl;
    }
};

int main(){
    string last_name, first_name, course;
    int age, experience, salary;

    cout<<"Gvari: ";
    cin>>last_name;
    cout<<"Saxeli: ";
    cin>>first_name;
    cout<<"asaki: ";
    cin>>age;
    cout<<"Gamocdileba: ";
    cin>>experience;
    cout<<"Salary: ";
    cin>>salary;
    cout<<"Course: ";
    cin>>course;

Lecturer myLecturer(last_name, first_name, age, experience, salary, course);
    myLecturer.display();

return 0;
}






#include <iostream>
#include <cstdlib>
#include <ctime>

using namespace std;

class Klasi_2 {
private:
    int (*arr)[5];

    void printOdd() {
        cout << "Kenti ricxvebi masivshi: ";
        for (int i = 0; i < 5; i++) {
            for (int j = 0; j < 5; j++) {
                if (arr[i][j] % 2 != 0) {
                    cout << arr[i][j] << " ";
                }
            }
        }
        cout << endl;
    }

public:
    Klasi_2(int matrix[5][5]) {
        arr = matrix;
    }

    static void odd(Klasi_2& obj) {
        obj.printOdd();
    }
};

int main() {
    srand(time(0));
    int matrix[5][5];

    cout << "Generirebuli matrica (5x5):" << endl;
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 5; j++) {
            matrix[i][j] = rand() % 100 + 1;
            cout << matrix[i][j] << "\t";
        }
        cout << endl;
    }

    Klasi_2 analyzer(matrix);
    Klasi_2::odd(analyzer);

    return 0;
}






#include <iostream>
#include <ctime>
#include <cstdlib>
#include <fstream>

using namespace std;

int main(){
    srand(time(0));
    int arr1[25];
    int arr2[18];

    for (int i=0; i<25; i++){
        arr1[i]=rand()%100+1;
    }

    ofstream outFile("file.txt");
    for (int i=0; i<25; i++){
        outFile<<arr1[i]<<" ";
    }
    outFile.close();

    ifstream inFile("file.txt");
    for (int i=0; i<18; i++){
        inFile>>arr2[i];
    }
    inFile.close();

    double prod = 1;
    cout<<"Meore masivis elementebi: ";
    for (int i=0; i<18; i++){
        cout<<arr2[i]<<" ";
        prod = prod * arr2[i];
    }
    cout<<endl;

    ofstream resultFile("file2.txt");
    resultFile<<"Pirvelu 18 elementis namravli:"<<prod<<endl;
    resultFile.close();

    cout<<"Pirveli 18 elementis namravli: "<<prod<<endl;

    return 0;
}






#include <iostream>
#include <fstream>
#include <string>

using namespace std;

class Employee {
protected:
    string fullName;
    double baseSalary;

public:
    Employee(string name, double salary) {
        fullName = name;
        baseSalary = salary;
    }
};

class Manager : public Employee {
public:
    int teamSize;
    double bonus;

    Manager(string name, double salary, int tSize, double b) 
        : Employee(name, salary) {
        teamSize = tSize;
        bonus = b;
    }

    void saveReport() {
        double totalSalary = baseSalary + bonus;

        cout << "\n--- Manager Report ---" << endl;
        cout << "Full Name: " << fullName << endl;
        cout << "Base Salary: " << baseSalary << endl;
        cout << "Team Size: " << teamSize << endl;
        cout << "Bonus: " << bonus << endl;
        cout << "Total Salary: " << totalSalary << endl;

        ofstream file("managers.txt", ios::app);
        file << "Name: " << fullName 
             << " | Base Salary: " << baseSalary 
             << " | Team Size: " << teamSize 
             << " | Bonus: " << bonus 
             << " | Total Salary: " << totalSalary << endl;
        file.close();

        cout << "Monacemebi warmatebit chaemata managers.txt failshi!" << endl;
    }
};

int main() {
    string fullName;
    double baseSalary, bonus;
    int teamSize;

    cout << "Sheiyvanet menejeris saxeli da gvari: ";
    getline(cin, fullName); 

    cout << "Sheiyvanet sabazo xelfasi: ";
    cin >> baseSalary;

    cout << "Sheiyvanet gundis zoma (team size): ";
    cin >> teamSize;

    cout << "Sheiyvanet bonusi: ";
    cin >> bonus;

    Manager mgr(fullName, baseSalary, teamSize, bonus);
    mgr.saveReport();

    return 0;
}

