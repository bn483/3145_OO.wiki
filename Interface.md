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
## Sample Case

### Description
Suppose you are going to develop apps about university and will have following university member.
Student -> Has student id
Can learning

Lecturer -> Has lecturer id
Can teaching

Assistants -> Has employee id

All the members should have a name & campus id.
There will be a course class where the lecturer will teach and the students will learn.
In some courses, Assistant sometimes can act as the teacher.
Because assistant is also a student, in some courses he can act as a student to learn.
How would you design the class ?


### Example

#### Note
Below is just one of the possible solutions, there will be multiple solutions that could be applied.
As you learn & have more understanding about OOP, you might be able to see the flaw of the design below.
```
class CampusMember {
    protected String memberId;
    protected String name;

    public CampusMember(String memberId, String name) {
        this.memberId = memberId;
        this.name = name;
    }
}

interface Learner {
    void learn();
}

interface Teacher {
    void teach();
}

class Student extends CampusMember implements Learner {
    private String studentId;

    public Student(String memberId, String name, String studentId) {
        super(memberId, name);
        this.studentId = studentId;
    }

    @Override
    public void learn() {
        System.out.println(String.format("Student %s is learning", name));
    }
}

class Lecturer extends CampusMember implements Teacher {
    private String lecturerId;

    public Lecturer(String memberId, String name, String lecturerId) {
        super(memberId, name);
        this.lecturerId = lecturerId;
    }

    @Override
    public void teach() {
        System.out.println(String.format("Lecturer %s is teaching", name));
    }
}

class Assistant extends Student implements Teacher {
    private String employeeId;

    public Assistant(String memberId, String name, String studentId, String employeeId) {
        super(memberId, name, studentId);
        this.employeeId = employeeId;
    }

    @Override
    public void learn() {
        System.out.println(String.format("Assistant %s is learning", name));
    }

    @Override
    public void teach() {
        System.out.println(String.format("Assistant %s is teaching", name));
    }
}

class ClassCourse {
    void doLearningActivity(Teacher teacher, List<Learner> learners) {
        teacher.teach();

        for (Learner learner : learners) {
            learner.learn();
        }
    }
}

public class Example {

    public static void main(String[] args) {
        ClassCourse classCourse = new ClassCourse();

        Lecturer lecturer = new Lecturer("111", "Ali", "L123");

        Student student1 = new Student("201", "Andi", "S201");
        Student student2 = new Student("202", "Budi", "S202");
        Assistant ast1 = new Assistant("202", "Charlie", "S202", "e202");

        List<Learner> learners = new ArrayList();
        learners.add(student1);
        learners.add(student2);
        learners.add(ast1); // ast as learner

        classCourse.doLearningActivity(lecturer, learners);

        // This course will be taught by an assistant.
        ClassCourse classCourse2 = new ClassCourse();
        Assistant ast2 = new Assistant("203", "Dedi", "S203", "e203");

        classCourse.doLearningActivity(ast2, learners);
    }
}

```