### Programming Assignment 4-1
#### DO FIRST :

The Employee class from the lecture is given below.  Use that class and add a method to it called  `yearlyFederalTax`  which computes the yearly federal tax on the salary.

The first line looks like   `double  yearlyFederalTax ()`

Write the method.  

> If the salary is greater than 0,000 then the tax is 28% of the salary.

> If the salary is greater than 0,000 and  <=  0,000  then the tax is 24% of the salary.

> If the salary is greater than 6,000  and  <=  0,000  then the tax is 20% of the salary.

> If the salary is  <=  6,000  then there is no tax.

*****************************************************************************

#### DO SECOND :

Below, a class `Account` is defined, and the class `Employee`, as defined in the lecture, is shown.

```java
class Account {
    public final static String CHECKING = "checking";
    public final static String SAVINGS = "savings";
    public final static String RETIREMENT = "retirement";
    private final static double DEFAULT_BALANCE = 0.0;
    private double balance;
    private String acctType;
    private Employee employee;

    Account(Employee emp, String acctType, double balance){
        employee = emp;
        this.acctType =acctType;
        this.balance = balance;
    }

    Account(Employee emp, String acctType){
        this(emp,acctType,DEFAULT_BALANCE);
    }
    public String toString() {
        return "type = "+acctType+", balance = "+balance;
    }
    public void makeDeposit(double deposit) {
        //implement
    }
    public boolean makeWithdrawal(double amount) {
        //implement
    }
}


//same as the Employee class defined in the lecture
class Employee {
    //constructor
    Employee(String aName, double aSalary, int aYear, int aMonth, int aDay) {
        name = aName;
        salary = aSalary;
        GregorianCalendar cal =
        new GregorianCalendar(aYear,aMonth-1,aDay);
        hireDay = cal.getTime();
    }

    // instance methods
    public String getName() {
        return name;
    }
    public double getSalary() {
        return salary;
    }

    //needs to be improved!!
    public Date getHireDay() {
        return hireDay;
    }

    public void raiseSalary(double byPercent) {
        double raise = salary * byPercent / 100;
        salary += raise;
    }

    //instance fields
    private String name;
    private double salary;
    private Date hireDay;
}
```

To create an instance of `Account`, you must pass in an `Employee` and a `String` name for an _account type_, and,
optionally, the starting balance. If you do not specify a starting balance, then the default balance
(which is defined by a constant, and initially set to the value 0.0) is used. The possible kinds of
account type are indicated by three public `static constants` – `CHECKING`, `SAVINGS`, and
`RETIREMENT`. These constants should always be used whenever an account type needs to be
specified by name.

In this assignment, do the following:

1. Add the following methods to the `Account` class:

    ```java    
    //updates the balance field
    **public void makeDeposit(double val);**
    ```

    ```java
    //updates the balance field and returns true, unless
    //withdrawal amount is too large; in that case,
    //it does not modify the balance field, and returns false
    **public boolean makeWithdrawal(double amount)**

2. Add a public accessor method for the field `acctType` and `balance`.

3. Write a method to the Account class called `computeInterest`.
      
    > The method returns the yearly interest amount for that account.

    > If the account is a checking account then the interest = `balance * 0.02`
    
    > If the account is a savings account then the interest = `balance * 0.04`
    
    > If the account is a retirement account then the interest = `balance * 0.05`

    The signature and return type of the method is `double computeInterest();`

4. Create a class `Main` having a `main` method that does the following:
     
    * It creates a new `Employee` object `employee` (you can invent your own arguments for the constructor)
    
    * Then it creates a checking account, savings account and retirement account for
    `employee`, each with a starting balance of $300.
    
    * Then it prints to the console the account data for each of these accounts (making
    use of the `toString()` method that has been provided in `Account`)

5. Correct the implementation of `getHireDay()` in `Employee`,
    (Use a  `GregorianCalendar`  object to hold the data.)

#### Extra Credit :
---

Read about `enum` and do the following.

1. Refactor the Account class so that the three account types `CHECKING`, `SAVINGS`,
`RETIREMENT`, are the three instances of an enumerated type called `AccountType`;
like Java classes, the `enum` should be placed in a separate file. After defining this `enum`
and removing the account types from the `Account` class, make the necessary changes to
instance variables and the constructors of `Account`.