# ATM-machine
Guess who is back :)

     import java.util.Scanner;

      public class Main {
       public static void main(String[] args) {
        Scanner scanner=new Scanner(System.in);

        double balance = 500 ;

        System.out.println("-+-ATM Machine-+-");
        System.out.print("Please Enter the Amount You want to withdraw From the Bank : ");
        double  withdraw = scanner.nextDouble();

        double balanceLeft = balance-withdraw;
        double balanceWillBeLeft = withdraw-balance;

        if (withdraw <= balance){
            System.out.println(withdraw+" are Withdrawn with " + balanceLeft+ " in the Bank");
        }
        else if (withdraw > balance){
            System.out.println("Balance is lower than " + withdraw + " in the Bank");
            System.out.println("You are $" + balanceWillBeLeft + " Short");
        }

        scanner.close();
    }
    }
