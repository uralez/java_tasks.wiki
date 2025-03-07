Thread in java can be created through extending the clas Thread or implementing the interface Runnable.

The examples are taken from https://lnkd.in/dSxMdWbu

### 1. Write a Java program to create a basic Java thread that prints "Hello, World!" when executed.

.ThreadExample1HelloWorld.java
[source,java]
----
public class ThreadExample1HelloWorld extends Thread{
    @Override
    public void run(){
        System.out.println("Hello, World!");
    }

    public static void main(String[] args){
        ThreadExample1HelloWorld thread = new ThreadExample1HelloWorld();
        thread.start();
    }
}
----

### 2. Write a Java program that creates two threads to find and print even and odd numbers from 1 to 20.
.ThreadExample2EvenOdd.java
[source,java]
----
/**
 * Два потока - чётный и нечётный - попеременно печатают каждый своё число
 * и затем передают управление своему собрату.
 * Two threads - Even and Odd - alternately each prints their own number
 * and then pass control to their fellow.
 */
public class ThreadExample2EvenOdd {
    private static int MAX_NUMBER = 20;
    // object by which the threads will be synchronized
    private static Object lock = new Object();
    private static boolean isEvenTurn = true;

    public static void main(String[] args){
        Thread evenThread = new Thread(() ->{
            // class Thread has method run(), the body of which we implement here
            for(int i = 0; i <= MAX_NUMBER; i += 2){
                synchronized(lock){
                    // wait until other thread works
                    // we wrap lock.wait() in while-loop and try-catch block
                    while(!isEvenTurn){
                        try{
                            lock.wait();
                        }catch(InterruptedException ex){
                            ex.printStackTrace();
                        }// end try-catch
                    }// end while
                    System.out.println("Even number from EvenThread: " + i);
                    isEvenTurn = false;
                    lock.notify();
                }// end synchronized (lock)
            }// end for 1...MAX_NUMBER
            System.out.println("Even thread finished.");
        });

        Thread oddThread = new Thread(() -> {
            for(int i = 1; i <= MAX_NUMBER; i += 2){
                synchronized(lock){
                    // wait until other thread works
                    // we wrap lock.wait() in while-loop and try-catch block
                    while(isEvenTurn){
                        try{
                            lock.wait();
                        }catch(InterruptedException ex){
                            ex.printStackTrace();
                        }
                    }// end while
                    System.out.println("Odd number from oddThread: " + i);
                    isEvenTurn = true;
                    lock.notify();
                }// end synchronized
            }// end for 1 ... MAX_NUMBER
            System.out.println("Odd thread finished.");
        });

        evenThread.start();
        oddThread.start();
    }
}
----

### 3. Write a Java program that sorts an array of integers using multiple threads.
.Threadexample3SortArray.java
[source,java]
----
import java.util.Arrays;

public class Threadexample3SortArray {
    private static final int ARRAY_SIZE = 400;
    private static final int NUM_THREADS = 4;

    public static void main(String [] args){
        int[] array = createArray();
        System.out.println("Before sorting: " + Arrays.toString(array));

        Thread[] threads = new Thread[NUM_THREADS];
        int segmentSize = ARRAY_SIZE / NUM_THREADS;

        for(int i = 0; i < NUM_THREADS; i++){
            int startIndex = i * segmentSize;
            int endIndex = (i == NUM_THREADS-1) ? ARRAY_SIZE-1 : (startIndex+segmentSize-1);
            threads[i] = new Thread(new SortTask(array, startIndex, endIndex));
            threads[i].start();
        }

        for(Thread thread : threads){
            try{
                thread.join();
            }catch(Exception ex){
                ex.printStackTrace();
            }
        }

        mergeSort(array, 0, ARRAY_SIZE-1);
        System.out.println("After sorting: " + Arrays.toString(array));
    }

    private static void mergeSort(int[] array, int left, int right) {
        if(left < right){
            int mid = (left + right) / 2;
            mergeSort(array, left, mid);
            mergeSort(array, mid+1, right);
            merge(array, left, mid, right);
        }
    }

    private static void merge(int[] array, int left, int mid, int right) {
        int[] temp = new int[right - left + 1];
        int i = left;//index in the left part of array
        int j = mid + 1;//index in the right part of array
        int k = 0;//index of temporal array

        while(i <= mid && j <= right){
            if(array[i] <= array[j]){
                temp[k++] = array[i++];
            }else{
                temp[k++] = array[j++];
            }
        }

        while (i <= mid){
            temp[k++] = array[i++];
        }
        while(j <= right){
            temp[k++] = array[j++];
        }

        System.arraycopy(temp, 0, array, left, temp.length);
    }

    /*
    Generate random array with values between 0(incl) and 400 (excl)
     */
    private static int[] createArray() {
        int[] array = new int[ARRAY_SIZE];
        for(int i = 0; i < ARRAY_SIZE; i++){
            array[i] = (int)(Math.random() * 400);
        }
        return array;
    }


    private static class SortTask implements Runnable {
        private int[] array;
        private int startIndex;
        int endIndex;

        public SortTask(int[] array, int startIndex, int endIndex) {
            this.array = array;
            this.startIndex = startIndex;
            this.endIndex = endIndex;
        }

        @Override
        public void run() {
            Arrays.sort(array, startIndex, endIndex);
        }
    }
}
----
Мы инициализируем массив из 400 элементов случайными числами. Затем мы делим его на 4 сегмента. Каждый сегмент мы упорядочиваем в отдельном потоке системной функцией Arrays.sort(), дожидаемся окончания работы всех потоков после чего рекурсивно делаем слияние частично упорядоченных подмассивов за линейное время с помощью другой системной нативной функции System.arrayCopy().

We initialize an array of 400 elements with random values. Then we divide it into 4 segments. We sort each segment in a separate thread using the system function Arrays.sort(), wait for all threads to finish and then recursively merge the partially sorted subarrays in linear time using another system native functon System.arrayCopy().
