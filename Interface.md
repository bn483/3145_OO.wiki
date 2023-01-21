## Description
Catatan kuliah OOP Interface


## Comparison with Abstract class
### Similiarity

#### Referencing child class
##### Abstract class
```
abstract class Vehicle {
    abstract void run();
}

class Car extends Vehicle {
    @Override
    void run() {
        System.out.println("Car is running");
    }
}

...
/* in main */
Vehicle vehicle = new Car(); // can referencing child class
vehicle.run();
...

```

##### Interface
```
interface Racer {
    void useTurbo();
}

class RacingCar implements Racer {
    @Override
    public void useTurbo() {
        System.out.println("Racing Car use turbo");
    }
}

...
/* in main */
Racer racer = new RacingCar(); // also can referencing the implementor class
racer.useTurbo();
...

```

### Differences

#### Members

Interface only can have constant attribute (static final) & method without implementation.
While abstract class not.
```
abstract class Vehicle {
    private int fuel; // can have property aside from 'static final' modifier

    Vehicle(int fuel) { // can have constructor
        this.fuel = fuel;
    }

    abstract void run();
}

class Car extends Vehicle {
    @Override
    void run() {
        System.out.println("Car is running");
    }
}
```

#### Interface

A class _can implement multiple Interface_, but can't extend multiple class
```
interface Racer {
    void useTurbo();
}

interface Swimmer {
    void swim();
}

class SpeedBoat implements Racer, Swimmer { // implement Racer & Swimmer

    @Override
    public void useTurbo() {
        System.out.println("Speedboat use turbo");
    }

    @Override
    public void swim() {
        System.out.println("Speed boat swim");
    }
}
```

### Sample Case
[Sample Case](https://github.com/bn483/3145_OO/wiki/Interface---Sample-Case)