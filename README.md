# MultithreadedProject_Parking-_System
public class RegistrarParking {

    private final int carId;

    public RegistrarParking(int carId) {
        this.carId = carId;
    }

    public int getCarId() {
        return carId;
    }
}
import java.util.LinkedList;
import java.util.Queue;

public class ParkingPool {

    private final Queue<RegistrarParking> queue = new LinkedList<>();
    private final int capacity;

    public ParkingPool(int capacity) {
        this.capacity = capacity;
    }

    public synchronized void addCar(RegistrarParking order) throws InterruptedException {
        while (queue.size() == capacity) {
            wait(); // parking full
        }
        queue.add(order);
        System.out.println("🚗 Car " + order.getCarId() + " arrived for parking.");
        notifyAll();
    }

    public synchronized RegistrarParking parkCar() throws InterruptedException {
        while (queue.isEmpty()) {
            wait(); // no cars
        }
        RegistrarParking order = queue.poll();
        notifyAll();
        return order;
    }
}
public class ParkingAgent extends Thread {

    private final ParkingPool pool;

    public ParkingAgent(String name, ParkingPool pool) {
        super(name);
        this.pool = pool;
    }

    @Override
    public void run() {
        try {
            while (true) {
                RegistrarParking order = pool.parkCar();
                System.out.println("🅿️ " + getName() + " parking car " + order.getCarId());
                Thread.sleep(2000); // simulate parking time
                System.out.println("✅ " + getName() + " finished parking car " + order.getCarId());
            }
        } catch (InterruptedException e) {
            System.out.println(getName() + " stopped.");
        }
    }
}
public class MainClass {

    public static void main(String[] args) {

        int totalCars = 10;        // N number of cars
        int totalAgents = 3;       // parking attendants
        int parkingCapacity = 5;   // slots

        ParkingPool pool = new ParkingPool(parkingCapacity);

        // Start parking agents
        for (int i = 1; i <= totalAgents; i++) {
            new ParkingAgent("Agent-" + i, pool).start();
        }

        // Register cars (Producer)
        for (int i = 1; i <= totalCars; i++) {
            try {
                RegistrarParking car = new RegistrarParking(i);
                pool.addCar(car);
                Thread.sleep(500); // cars arrive at different times
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}
