import java.util.Scanner;

public class Pattern1 {
    public static void main(String1[] args) {
        Scanner input=new Scanner(System.in);
        System.out.println("Enter any num :");
        int n;
        n=input.nextInt();
        for(int i=0;i<=n;i++){
            for(int j=1;j<=n;j++){
                System.out.print(j+" ");
            }
            System.out.print("\n");
        }
    }
    
}
