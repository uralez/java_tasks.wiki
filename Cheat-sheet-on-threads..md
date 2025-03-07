Thread in java can be created through extending the clas Thread or implementing the interface Runnable.

The examples are taken from https://lnkd.in/dSxMdWbu

### 1. Write a Java program to create a basic Java thread that prints "Hello, World!" when executed.

`public class ThreadExample1HelloWorld extends Thread{`
 `@Override`
 `public void run(){`
 `System.out.println("Hello, World!");`
 `}`

 `public static void main(String[] args){`
 `ThreadExample1HelloWorld thread = new ThreadExample1HelloWorld();`
 `thread.start();`
 `}`
`}`

### 2. Write a Java program that creates two threads to find and print even and odd numbers from 1 to 20.
`public class ThreadExample2EvenOdd {
    private static int MAX_NUMBER = 20;
    // object by which the threads will be synchronized
    private static Object lock = new Object();
`
