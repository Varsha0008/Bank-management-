#include<iostream>
#include<fstream>
#include<string>
#include<ctime>
using namespace std;

class BankAccount {
public:
    int accno;
    char name[50];
    float balance;
    char acctype[20]; // saving or current

    void createAccount() {
        cout << "\nEnter Account Number: ";
        cin >> accno;
        cout << "Enter Account Holder Name: ";
        cin.ignore();
        cin.getline(name, 50);
        cout << "Enter Account Type (Saving/Current): ";
        cin.getline(acctype, 20);
        cout << "Enter Initial Deposit: ";
        cin >> balance;
        cout << "\nAccount created successfully!\n";
    }

    void showAccount() {
        cout << "\nAccount No: " << accno;
        cout << "\nName: " << name;
        cout << "\nType: " << acctype;
        cout << "\nBalance: Rs." << balance << "\n";
    }

    void deposit(float amount) {
        balance += amount;
        cout << "\nAmount deposited! New Balance: Rs." << balance << "\n";
    }

    bool withdraw(float amount) {
        if(amount > balance) {
            cout << "\nInsufficient balance!\n";
            return false;
        }
        balance -= amount;
        cout << "\nAmount withdrawn! New Balance: Rs." << balance << "\n";
        return true;
    }

    float calculateInterest(int months) {
        // simple interest at 4% per year for saving accounts
        float rate = 4.0;
        float interest = (balance * rate * months) / (12 * 100);
        return interest;
    }
};

void createNewAccount() {
    BankAccount acc;
    ofstream file("bank.dat", ios::binary | ios::app);
    acc.createAccount();
    file.write((char*)&acc, sizeof(acc));
    file.close();
}

void showAllAccounts() {
    BankAccount acc;
    ifstream file("bank.dat", ios::binary);

    if(!file) {
        cout << "\nNo accounts found!\n";
        return;
    }

    cout << "\n--- All Accounts ---\n";
    while(file.read((char*)&acc, sizeof(acc))) {
        acc.showAccount();
        cout << "-------------------\n";
    }
    file.close();
}

void depositMoney() {
    int accno;
    float amount;
    BankAccount acc;
    fstream file("bank.dat", ios::binary | ios::in | ios::out);
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accno;
    cout << "Enter amount to deposit: ";
    cin >> amount;

    while(file.read((char*)&acc, sizeof(acc))) {
        if(acc.accno == accno) {
            acc.deposit(amount);
            int pos = file.tellg();
            file.seekp(pos - sizeof(acc));
            file.write((char*)&acc, sizeof(acc));
            found = true;
            break;
        }
    }

    file.close();
    if(!found) cout << "\nAccount not found!\n";
}

void withdrawMoney() {
    int accno;
    float amount;
    BankAccount acc;
    fstream file("bank.dat", ios::binary | ios::in | ios::out);
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accno;
    cout << "Enter amount to withdraw: ";
    cin >> amount;

    while(file.read((char*)&acc, sizeof(acc))) {
        if(acc.accno == accno) {
            if(acc.withdraw(amount)) {
                int pos = file.tellg();
                file.seekp(pos - sizeof(acc));
                file.write((char*)&acc, sizeof(acc));
            }
            found = true;
            break;
        }
    }

    file.close();
    if(!found) cout << "\nAccount not found!\n";
}

void checkBalance() {
    int accno;
    BankAccount acc;
    ifstream file("bank.dat", ios::binary);
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accno;

    while(file.read((char*)&acc, sizeof(acc))) {
        if(acc.accno == accno) {
            cout << "\nAccount Holder: " << acc.name;
            cout << "\nCurrent Balance: Rs." << acc.balance << "\n";
            found = true;
            break;
        }
    }
    file.close();
    if(!found) cout << "\nAccount not found!\n";
}

void showInterest() {
    int accno, months;
    BankAccount acc;
    ifstream file("bank.dat", ios::binary);
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accno;
    cout << "Enter number of months: ";
    cin >> months;

    while(file.read((char*)&acc, sizeof(acc))) {
        if(acc.accno == accno) {
            float interest = acc.calculateInterest(months);
            cout << "\nSimple Interest for " << months << " months: Rs." << interest << "\n";
            cout << "Total amount after interest: Rs." << (acc.balance + interest) << "\n";
            found = true;
            break;
        }
    }
    file.close();
    if(!found) cout << "\nAccount not found!\n";
}

int main() {
    int choice;
    cout << "=== Bank Management Application ===\n";

    do {
        cout << "\n1. Create New Account";
        cout << "\n2. Show All Accounts";
        cout << "\n3. Deposit Money";
        cout << "\n4. Withdraw Money";
        cout << "\n5. Check Balance";
        cout << "\n6. Calculate Interest";
        cout << "\n7. Exit";
        cout << "\n\nEnter your choice: ";
        cin >> choice;

        switch(choice) {
            case 1: createNewAccount(); break;
            case 2: showAllAccounts(); break;
            case 3: depositMoney(); break;
            case 4: withdrawMoney(); break;
            case 5: checkBalance(); break;
            case 6: showInterest(); break;
            case 7: cout << "\nThank you for using our bank!\n"; break;
            default: cout << "\nWrong choice!\n";
        }
    } while(choice != 7);

    return 0;
}
