class ThreadClass extends Thread
{
private int i;
@Override
public void run()
{
System.out.println(i++);
}
}

public class ThreadMain
{
public static void main(String[] ar)
{
ThreadClass tc = new ThreadClass();
tc.start();
tc.run();
tc.run();
}

}