Windows PowerShell
Copyright (C) 2016 Microsoft Corporation. All rights reserved.

PS C:\Users\ZekeLabs> scala
Welcome to Scala 2.12.1 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_111
Type in expressions for evaluation. Or try :help.

scala> 2.1.*(4.3)
res0: Double = 9.03

scala> 2.1.* 4.3
<console>:1: error: ';' expected but double literal found.
2.1.* 4.3
      ^

scala> 2.1* 4.3
res1: Double = 9.03

scala> object Car {
     | def drive { println("drive car") }
     | }
defined object Car

scala> Car.drive
drive car

scala> new Car()
<console>:12: error: not found: type Car
       new Car()
           ^

scala>

scala>

scala>

scala> trait Shape{
     | def area:Double
     | }
defined trait Shape

scala> object Shape{
     | private class Circle(radius:Double) extends Shape{
     | override val area = 3.14*radius*radius
     | }
     | private class Rectangle(height:Double, length:Double) extends Shape
     | override val area = height*length
     | }
     |
     | def apply(height:Double,length:Double) : Shape = new Rectangle(heig
     | def apply(radius:Double) : Shape = new Circle(radius)
     |
     | }
defined object Shape
warning: previously defined trait Shape is not a companion to object Shape
Companions must be defined together; you may wish to use :paste mode for t

scala>

scala> val c = new Shape(2)
<console>:12: error: trait Shape is abstract; cannot be instantiated
       val c = new Shape(2)
               ^

scala> val c = Shape(2)
c: Shape = Shape$Circle@69ed5ea2

scala> val c = Shape(2,5)
c: Shape = Shape$Rectangle@34136bd1

scala> c.area
res4: Double = 10.0

scala> val c = Shape(2)
c: Shape = Shape$Circle@785ed99c

scala> c.area
res5: Double = 12.56

scala> import scala.xml._
import scala.xml._

scala> import scala.collection.mutable.HashMap
import scala.collection.mutable.HashMap

scala> import scala.collection.immutable.{TreeMap,TreeSet}
import scala.collection.immutable.{TreeMap, TreeSet}

scala> object Mouse{
     | def sound = "Mic-Mic"
     | }
defined object Mouse

scala> import Mouse._
import Mouse._

scala> sound
res6: String = Mic-Mic

scala>

scala> class Vehicle(speed : Int){
     | val mph: Int = speed
     | def race() = println("Racing")
     | }
defined class Vehicle

scala> class Car(speed : Int) extends Vehicle(speed){
     | override val mph: Int = speed
     | override def race() = println("Racing car")
     | }
defined class Car
warning: previously defined object Car is not a companion to class Car.
Companions must be defined together; you may wish to use :paste mode for t

scala> new Car(1000)
res7: Car = Car@49631cfb

scala> val c = new Car(1000)
c: Car = Car@350bbd5d

scala> c.race()
Racing car

scala> c.mph
res9: Int = 1000

scala> val c = new Vehicle(1000)
c: Vehicle = Vehicle@23bd047f

scala> c.race()
Racing

scala> trait flying {
     | def fly() = println("flying")
     | }
defined trait flying

scala> trait floating gliding {
<console>:1: error: ';' expected but identifier found.
trait floating gliding {
               ^

scala> trait floating,gliding {
<console>:1: error: ';' expected but ',' found.
trait floating,gliding {
              ^

scala> trait gliding {
     | def glide() = println("glide")
     | }
defined trait gliding

scala> class EnjoyFly(speed:Int) extends Vehicle(speed) with flying with g
     | override def fly() = println("Flying")
     | override def glide() = println("Gliding")
     | }
defined class EnjoyFly

scala> val v = new EnjoyFly(10000)
v: EnjoyFly = EnjoyFly@59f7c106

scala> v.fly()
Flying

scala> v.glide()
Gliding

scala> v.racing()
<console>:22: error: value racing is not a member of EnjoyFly
       v.racing()
         ^

scala>

scala>

scala> v.race()
Racing

scala>

scala> class classStuff(name:String, age:Int)
defined class classStuff

scala> case Stuff(name:String, age:Int)
<console>:1: error: illegal start of definition
case Stuff(name:String, age:Int)
^

scala> case class Stuff(name:String, age:Int)
defined class Stuff

scala> val s = Stuff("Awantik",8787)
s: Stuff = Stuff(Awantik,8787)

scala> val t = Stuff("Awantik",8787)
t: Stuff = Stuff(Awantik,8787)

scala> s == t
res15: Boolean = true

scala> class Stuff(name:String, age:Int)
defined class Stuff
warning: previously defined object Stuff is not a companion to class Stuff
Companions must be defined together; you may wish to use :paste mode for t

scala> val s = Stuff("Awantik",8787)
s: Stuff = Stuff(Awantik,8787)

scala> val t = Stuff("Awantik",8787)
t: Stuff = Stuff(Awantik,8787)

scala> s == t
res16: Boolean = true

scala>

scala>

scala>

scala> class MyStuff(name:String, age:Int)
defined class MyStuff

scala> val t = MyStuff("Awantik",8787)
<console>:20: error: not found: value MyStuff
       val t = MyStuff("Awantik",8787)
               ^

scala> class MyStuff(name:String, age:Int)
defined class MyStuff

scala>

scala>

scala>

scala>

scala> val t = new MyStuff("Awantik",8787)
t: MyStuff = MyStuff@1edf52e6

scala> val y = new MyStuff("Awantik",8787)
y: MyStuff = MyStuff@5542418c

scala> t == y
res17: Boolean = false

scala>

scala>

scala>

scala> class Some(val u: Int) extends AnyVal{
     | def twice() = u*2
     | }
defined class Some

scala> val v = new Some(5)
v: Some = Some@5

scala> v.twice()
res18: Int = 10

scala> val v = new Some(50)
v: Some = Some@32

scala> val add = (x:Int, y:Int) => x+y
add: (Int, Int) => Int = $$Lambda$1366/1989877020@c5e7696

scala> add(6,9)
res19: Int = 15

scala> val rectArea:(Int, Int) => Int = (width:Int, height:Int) => {
     | width*height
     | }
rectArea: (Int, Int) => Int = $$Lambda$1370/2038211362@570ede3b

scala> rectArea(6,9)
res20: Int = 54

scala> val rectArea = (width:Int, height:Int) => width*height
rectArea: (Int, Int) => Int = $$Lambda$1371/1901405112@4f239a76

scala> rectArea(6,9)
res21: Int = 54

scala> val r : Int = 7
r: Int = 7

scala> (i : Int) => { i* 2 }
res22: Int => Int = $$Lambda$1372/1547929493@3b4b2c03

scala>

scala> def op( funcparam: (Int,Int) => Int, num1: Int, num2: Int){
     | funcparam(num1,num2)
     | }
op: (funcparam: (Int, Int) => Int, num1: Int, num2: Int)Unit

scala> op(rectArea,6,9)

scala> def op( funcparam: (Int,Int) => Int, num1: Int, num2: Int){
     | println(funcparam(num1,num2))
     | }
op: (funcparam: (Int, Int) => Int, num1: Int, num2: Int)Unit

scala> op(rectArea,6,9)
54

scala> def greeting() = (name:String) => "Hello" + name
greeting: ()String => String

scala> f = greeting()
<console>:21: error: not found: value f
       f = greeting()
       ^
<console>:23: error: not found: value f
val $ires3 = f
             ^

scala> val f = greeting()
f: String => String = $$Lambda$1377/1286885448@5d72dd86

scala> f("Awantik")
res25: String = HelloAwantik