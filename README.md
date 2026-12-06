# CODEALPHA_Calculator-task-1
🟢 TASK 1: Advanced Calculator in C
Features
1. Addition (+)
2. Subtraction (-)
3. Multiplication (*)
4. Division (/)
5. Modulus (%)
6. Exit option
7. Division by zero handling
8. Continuous calculation

#include <stdio.h>

int main()
{
    int choice;
    float a, b, result;

    printf("\n=================================\n");
    printf("       SMART CALCULATOR\n");
    printf("=================================\n");

    do
    {
        printf("\n----------- MENU -----------\n");
        printf("1. Addition (+)\n");
        printf("2. Subtraction (-)\n");
        printf("3. Multiplication (*)\n");
        printf("4. Division (/)\n");
        printf("5. Modulus (%%)\n");
        printf("6. Exit\n");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        if (choice >= 1 && choice <= 5)
        {
            printf("Enter first number: ");
            scanf("%f", &a);

            printf("Enter second number: ");
            scanf("%f", &b);
        }

        switch(choice)
        {
            case 1:
                result = a + b;
                printf("\nResult = %.2f\n", result);
                break;

            case 2:
                result = a - b;
                printf("\nResult = %.2f\n", result);
                break;

            case 3:
                result = a * b;
                printf("\nResult = %.2f\n", result);
                break;

            case 4:
                if (b != 0)
                {
                    result = a / b;
                    printf("\nResult = %.2f\n", result);
                }
                else
                {
                    printf("\nError! Division by zero is not allowed.\n");
                }
                break;

            case 5:
                if ((int)b != 0)
                {
                    printf("\nResult = %d\n", (int)a % (int)b);
                }
                else
                {
                    printf("\nError! Modulus by zero is not allowed.\n");
                }
                break;

            case 6:
                printf("\nThank you for using Smart Calculator!\n");
                break;

            default:
                printf("\nInvalid choice! Try again.\n");
        }

    } while(choice != 6);

    return 0;
}

Example Output
=================================
       SMART CALCULATOR
=================================

----------- MENU -----------
1. Addition (+)
2. Subtraction (-)
3. Multiplication (*)
4. Division (/)
5. Modulus (%)
6. Exit

Enter your choice: 1

Enter first number: 50
Enter second number: 20

Result = 70.00
