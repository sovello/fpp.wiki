Programming Assignment 5-3

In this lab, we introduce some refinements to the requirements for Lab 4-2 that will lead  to an application of polymorphism. The starting point for this lab is therefore the code you wrote for Lab 4-2.

Add on one thing at a time.  Do NOT try and code everything at once!

We now add the following 3 requirements for managing Accounts:

when balance is read for checking account, a $5 monthly service charge
will be subtracted.  Assume this is done only once per month.

when a withdrawal is made from a retirement account, a 2% penalty
is applied to the balance.  Assume this is done only once per month.

when balance is read for savings, a 0.25% monthly interest rate is applied.  This is added to the balance.  Assume this is done only once per month.

Now, the algorithms for performing withdrawals, deposits, and reading balance differ (in some cases) among the different types of accounts. So you will implement these new requirements by introducing three subclasses of Account: CheckingAccount, SavingsAccount, and  RetirementAccount.

With these new subclasses, you will also introduce some improvements in the code for Lab 4-2. Here are areas that need improvement together with suggested improvements:

(1) Each of the new subclasses will keep track of its own account type; however, you will not need to store this value as an instance variable any longer. Just provide the relevant value in the getAcctType() method of each subclass. For example, in CheckingAccount:
public String getAcctType() {
       return “CHECKING”;
       }

As a result, you will need to modify the constructors in Account – they will no longer have an acctType argument.


(2) In Lab 4-2, Accounts are listed separately in the Employee class; these should instead be stored in some kind of a list. This will allow you to add new types of Accounts in the (hypothetical) future without having to add new instance variables to Employee (recall the Open-Closed Principle).

//lab 4-2 code…
public class Employee {
       private Account savingsAcct;
               private Account checkingAcct;
                       private Account retirementAcct;
                       ...
                       }

                                //Replace with

public class Employee {
       private ArrayList accounts;
       ...
       }


An ArrayList is a standard class in Java that allows collections of objects.
More on this soon.



(3) Since we do not wish to store accounts in separate instance variables (since you will be storing accounts in a list, as above), the createXXX methods need to be modified:

     For ArrayList :  look at the end of the presentation file for the inheritance lesson
                                    called    lesson5-inherit.doc.
                                                                   Also look at file     lesson5-presentation_2.ppt


(4) Some of the methods in Employee may need to be recoded to make use of the
ArrayList.

Use Polymorphism whenever appropriate!


(5) If a withdrawal cannot be made (because of insufficient funds), a message should appear in the console indicating this fact.


(6) Implement the new rules for reading balances and making withdrawals (listed at the top of this lab) in the following way. Provide the standard behavior for these functions (reading balance just returns the balance; making withdrawal just deducts the amount from the balance) in the Account superclass. But in cases where one of the rules above requires further processing, implement the additional processing by overriding the Account method in the relevant subclass.

For example, here is the implementation of  getBalance in SavingsAccount:
Assume this getBalance method gets called only once per month.
       public double getBalance() {
                     double baseBalance = super.getBalance();
                                        double interest = (0.25/100)*baseBalance;
                                                        return baseBalance + interest;
                                                               }
                                                               (One more improvement: 0.25 should be represented as a constant in SavingsAccount)


(7) The getFormattedAccountInfo method of Employee was implemented by checking whether each type of Account was null, and if not, reading the account information from it, and accumulating the results into an output String.

Now, all this can be accomplished by looping through the ArrayList and gathering the same information.  Do this.

(8) In the main method, we now want to make this a more interesting console application.

When the application starts, the User should see:

A. See a report of all accounts.
B. Make a deposit.
C. Make a withdrawal.
Make a selection (A/B/C):

       If A is selected, then output the formatted report that you generated for Prog4-2.

          If B is selected, the User should then interact with the system as in the following:

A. See a report of all accounts.
B. Make a deposit.
C. Make a withdrawal.
Make a selection (A/B/C): B

0. Jim Daley
1. Bob Reuben
2. Susan Randolph
Select an employee: (type a number) 2

0. checking
1. savings
2. retirement
Select an account: (type a number) 1

Deposit amount: 300.00

                After the deposit is made, the User should see:

                          $300.0 has been deposited in the
                          savings account of Susan Randolph

The indexed list of Employee names, as displayed above, should be obtained by reading the array of Employees (created in the main method, as in Lab 4-2) However, the main method should not have access to the actual ArrayList stored in Employee (violation of encapsulation). It can call methods in the
Employee class.


The same sequence of prompts as above should occur if the User initially selects C instead of B.


            In this assignment, here are some of the classes that you will need.

                    Main.java
                                        Account.java
                                                                SavingsAccount.java
                                                                                        RetirementAccount.java
                                                                                                                CheckingAccount.java
                                                                                                                                        Employee.java



   (9)  Write a method in the main class called  ‘totalOfAllBalances’  which computes the sum of All the balances in the bank.  Use polymorphism where appropriate.


**********************************************************************


 10)  Change the accounts so that they are all in one ArrayList.
          ArrayList <Account>  arr  =  new  ArrayList <Account> ;

         You will need to create code with Inheritance.
                   For example,    class Savings  extends  Account;
                             Draw an inheritance diagram.

          Now write the method  totalOfAllBalances  again, going through the ArrayList
                    and using Polymorphism.  (DEFINITELY DO FOR EXAMS).


   11)  Level 2 :  In the main class create an  ArrayList  of Employee objects.
             ArrayList <Employee>  arr2  =  new  ArrayList <Employee> ;


           Then write the method  forAllEmployeesTotalOfAllBalances
                      Use Polymorphism!
                      