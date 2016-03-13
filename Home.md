## 1 OOP Principles

**1.1Inheritance**

In this project Inheritance was achieved in both the ways by extending a class and implementing an interface. Since MaleSwimmer/FemaleSwimmer exhibit basic properties of Swimmer those two classes were extended by Swimmer class. Not only that, Swimmer, Judge, SupportingStaffMember can be referred to as person that means they have all the common properties that a person posses. So those classes were inherited by Person class to bring all the common features to a one place. 
For Generalisation relationships (i.e. extending a class by another class) 
Note: Swimmer, MaleSwimmer, FemaleSwimmer, Judge, SupportingStaffMember, Spectator are some model classes.
Swimmer IS-A Person		 :	Line number 13 in Swimmer class 
MaleSwimmer IS-A Swimmer	 :	Line number 8 in MaleSwimmer class
FemaleSwimmer IS-A Swimmer	 :	Line number 8 in FemaleSwimmer class
Judge IS-A Person			 :	Line number 8 in Judge class
SupportingStaffMember IS-A Person :	Line number 8 in SupportingStaffMember class
Spectator IS-A Person 		 :	Line number 11 in Spectator class
ScoreBoard IS-A Observable 		 : 	Line number 18 in ScoreBoard class

For Realization relationship( i.e. implementing an interface)
Person IS-A Serializable		 : 	Line number 10 in Person class. Since Swimmer, Judge, SupportingStaffMemeber and Spectator are child classes of Person they too exhibit IS-A relationship to Serializable interface.
SwimmingEvent IS-A Serializable      : 	Line number 14 in SwimmingEvent class

**1.2 Abstraction**

Abstraction was achieved by declaring few classes and some methods abstract. Person class and Swimmer class are not allowed to create objects so they were declared as abstract. Furthermore four methods in the Swimmer class, are differently executed by it’s child classes, to achieve that those methods were declared as abstract. So Swimmer class does not know any implementation data of those four methods.
Refer   Person class 	    :   	Line number 10
	Swimmer class    :       Line numbers 14, 69, 76, 83, 90
	
In this project, abstract data types were used( ADT ) in most of the classes. Some of them are Queue<E>, ArrayList<E>, Map<E> 
Refer for ArrayList<E>, 
          SwimmingEvent class  :  Line number 16 - 20            SwimmingPool class : Line number 17 
for Queue<E>,
		ScoreBoard class	: 	Line number 	21, 24 
for Map<E>,
		ScoreBoard class 	: 	Line number 27

**1.3 Polymorphism** 

Since most of the classes exhibit IS-A relationship, parent class reference has used to refer to a child class object.
Refer,
	In TrackPeople class	:   Line number 164 return type is Person.(Swimmer, Judge, 					    Spectator, and SupportingStaffMember object types are returned       			               from that method)
	TrackPeople class 	:    Line number 181 requesting a Person parameter  representing all 				     the child classes.
	SwimingCompetition class  : 	   Line number 45, method addPeopleToTheCompetition ask 					   for parameter type of Person even though other classes 						   such as Swimmer Judge etc. are passed to that method.

**1.4 Encapsulation** 

All the attributes of a class are made private having public getters and setters to get and change their values to ensure structural changes remain local. So the users of these codes do not affect from internal changes.
Refer Person class it has a private name while having a public getName() method  :  Line numbers 13, 23 - 25.
Refer SwimLane class it has 3 private variables while having five public methods to set and get values    :    Line numbers  15 - 17, 19 - 41
SwimmingEvent class : Line numbers 16 - 30
In all the other classes this technique was implemented to hide data members.

## 2  How Concurrency Controls were Implemented

Multiple threads had to used in order to move swimmer, to display finishing times on score board, and to display results on the score board.
For each swimmer, one thread is maintained in the Swimmer class to update a private integer named currentPosition.(Refer line number 125 -148 in Swimmer class) In the GUI there is another thread to get that currentPosition value and change the location of the respective JLabel of the swimmer.(Refer line number 919 - 963 in SwimmingPoolGUI gui class) 
In java Threads are unsafe with Swing components because of that Event Dispatch Thread had to use in order to update the JLabels.(Refer line number 715-722 in SwimmingPoolGUI gui class)
note that the thread in the Swimmer class which updates the int currentPosition and thread that is updating the location of the respective JLabel are maintained by the “same ReentrantLock”.

In order to keep update score board with time one thread was used in ScoreBoard class (Refer line number 56 - 76)  and to give final results another thread was used in the same class (Refer line number 124 - 141) and to update JLabels in the gui there is another thread (Refer line number 965 - 982 in SwimmingPoolGUI gui class) note that these three threads that were mentioned are maintained with a “same ReentrantLock” in order to avoid thread problems.   
 
## 3 How the Observer and Observable was implemented

In this project whenever the competition is over that means all swimmers have finished the game ScoreBoard class will notify all the spectators that are in the competition by the method scoreOut()  (Line number 146 - 149) and there is a method named focusOnSwimmer() (Line number 23 - 25 in Spectator class) that would invoke update() method (Line number 28 -30) in Spectator class that would do cheering whenever  Spectators are notified by the ScoreBoard.
This was implemented by extending Observable class to ScoreBoard where as Spectator was implemented by Observer interface. (Observable and Observer are in java.util package)
