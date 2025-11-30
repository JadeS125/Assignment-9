import java.util.Stack;
import java.util.Queue;
import java.util.LinkedList;


public class Main {
    public static void main(String[] args){
  
        Stack<Integer> stax = new Stack<>();
        
        stax.push(70);
        stax.push(34);
        stax.push(807);
        stax.push(61);
        stax.push(28);
        stax.push(563);
        stax.push(492);
        stax.push(386);
        //Getting max and min using the first element of the stack
        int max = stax.get(0);
        int min = stax.get(0);
        // Looping through the stack to find the max and min values
        for (int x : stax) {     
            if (x > max) max = x;
            if (x < min) min = x;
        }

        System.out.println("Max value in the stack: " + max);
        System.out.println("Min value in the stack: " + min);
        System.out.println(stax.size());



        
        LinkedList <Integer> linky = new LinkedList<>();

        linky.add(10);
        linky.add(20);
        linky.add(30);
        linky.add(40);
        linky.add(50);
        // finding the middle index by dividing size by 2
        int middleIndex = linky.size() / 2;

        int middleValue = linky.get(middleIndex);

        System.out.println("Middle value: " + middleValue);

  

        Queue <Integer> customerserviceQueue = new LinkedList<>();
        customerserviceQueue.add(500);
        customerserviceQueue.add(501);
        customerserviceQueue.add(510);
        customerserviceQueue.add(600);
        customerserviceQueue.add(601);

        
        System.out.println(customerserviceQueue.add(506));
        System.out.println(customerserviceQueue.poll());
        System.out.println(customerserviceQueue.peek());
        System.out.println(customerserviceQueue);
        
    }
}
