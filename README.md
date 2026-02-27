import java.util.Scanner;

public class MarksCalculator {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of subjects: ");
        int n = sc.nextInt();

        int total = 0;

        for (int i = 1; i <= n; i++) {
            System.out.print("Enter marks: ");
            int m = sc.nextInt();
            total = total + m;
        }

        double avg = total / (double)n;
        String grade;

        if (avg >= 90)
            grade = "A";
        else if (avg >= 75)
            grade = "B";
        else if (avg >= 60)
            grade = "C";
        else if (avg >= 50)
            grade = "D";
        else
            grade = "F";

        System.out.println("Total Marks = " + total);
        System.out.println("Average Percentage = " + avg);
        System.out.println("Grade = " + grade);
    }
}
