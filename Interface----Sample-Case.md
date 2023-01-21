
## Sample Case

### Description
Suppose you are going to develop apps about university and will have following university member.
```
Student -> Has student id

Lecturer -> Has lecturer id

Assistants -> Has employee id
```

All the members should _have a _name_ & campus id_.  
There will be a course class where the lecturer will teach and the students will learn.  
In some courses, Assistant sometimes _can act as the teacher_.  
Because _assistant is also a student_, in some courses he can _act as a student to learn_.  
How would you design the class ?


### Example

#### Note
_Below is just one of the possible solutions, there will be multiple solutions that could be applied._  

_As you learn & have more understanding about OOP, you might be able to see the flaw of the design below._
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

### Additional Requirement
After a while, the university decided to allow person have a who wants to have trial, to follow a course as a temporary student.  
This person is not member of campus.
```
class GuestStudent implements Learner {
    private String name;

    public GuestStudent(String name) {
        this.name = name;
    }

    @Override
    public void learn() {
        System.out.println(String.format("Guest student %s is learning", name));
    }
}
/* main */
GuestStudent guestStudent = new GuestStudent("Mukhtar");

List<Learner> learners = new ArrayList();
        learners.add(student1);
        learners.add(student2);
        learners.add(ast1); 
        learners.add(guestStudent);
```