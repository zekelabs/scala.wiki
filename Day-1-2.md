PS D:\> scala
Welcome to Scala 2.12.1 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_111).
Type in expressions for evaluation. Or try :help.

scala>

scala>

scala>

scala>

scala> val x = 5
x: Int = 5

scala> x = 7
<console>:12: error: reassignment to val
       x = 7
         ^

scala> var z = 6
z: Int = 6

scala> z = 9
z: Int = 9

scala> z*z
res0: Int = 81

scala> x*x
res1: Int = 25

scala> res0 + res1
res2: Int = 106

scala> val c = z + y
<console>:12: error: not found: value y
       val c = z + y
                   ^

scala> val c = z + x
c: Int = 14

scala>

scala>

scala>

scala> c
res3: Int = 14

scala> val x = 3.5
x: Double = 3.5

scala> val c = println('hello')
<console>:1: error: unclosed character literal
val c = println('hello')
                      ^

scala> val c = println("hello")
hello
c: Unit = ()

scala> val x: Byte = 30
x: Byte = 30

scala> val x: Byte = 30
x: Byte = 30

scala> val x: Byte = 30
x: Byte = 30

scala> val d : Double = 99
d: Double = 99.0

scala> val x = false
x: Boolean = false

scala> val c = 'c'
c: Char = c

scala> def fun(arg: Int): Unit = {
     | }
fun: (arg: Int)Unit

scala> def fun(arg: Int): Int = {6}
fun: (arg: Int)Int

scala> fun(5)
res4: Int = 6

scala> def fun(arg: Int): Int = {}
<console>:11: error: type mismatch;
 found   : Unit
 required: Int
       def fun(arg: Int): Int = {}
                                ^

scala> val hello = "Hello"
hello: String = Hello

scala> println(hello)
Hello

scala> val book = "Beginning Life with Scala"
book: String = Beginning Life with Scala

scala> s"Reading book on ${book}"
res6: String = Reading book on Beginning Life with Scala

scala> val book = "Scala"
book: String = Scala

scala> s"Reading book on ${book}"
res7: String = Reading book on Scala

scala>

scala> def hello() = {"Hello World"}
hello: ()String

scala> hello
res8: String = Hello World

scala> hello()
res9: String = Hello World

scala> def hello():String = {"Hello World"}
hello: ()String

scala> def hello() = "Hello World"
hello: ()String

scala> def hello = "Hello World"
hello: String

scala> hello
res10: String = Hello World

scala> hello()
<console>:13: error: not enough arguments for method apply: (index: Int)Char in class St
Unspecified value parameter index.
       hello()
            ^

scala> def hello() = "Hello World"
hello: ()String

scala>

scala> def square(i:Int) = {i*i}
square: (i: Int)Int

scala> square(5)
res12: Int = 25

scala> def square(i:Int,j:Int) = {i*j}
square: (i: Int, j: Int)Int

scala> square(5,6)
res13: Int = 30

scala> def square(i:Int,j:Int): Int = {i*j}
square: (i: Int, j: Int)Int

scala> var books:Array[String] = new Array[String](3)
books: Array[String] = Array(null, null, null)

scala>

scala> var books = new Array[String](3)
books: Array[String] = Array(null, null, null)

scala>

scala>

scala> var books = Array("abc","def","ghi")
books: Array[String] = Array(abc, def, ghi)

scala> books
res14: Array[String] = Array(abc, def, ghi)

scala> println(books)
[Ljava.lang.String;@6f6a2ac8

scala> println(books(0))
abc

scala> println(books(3))
java.lang.ArrayIndexOutOfBoundsException: 3
  ... 29 elided

scala> books(2) = "Great Buddy"

scala> books
res19: Array[String] = Array(abc, def, Great Buddy)

scala> val empty = List()
empty: List[Nothing] = List()

scala> val l = List("Scala","Java","Python")
l: List[String] = List(Scala, Java, Python)

scala> l(0)
res20: String = Scala

scala> l(0) = "kjsksjd"
<console>:13: error: value update is not a member of List[String]
       l(0) = "kjsksjd"
       ^

scala> val empty = Nil
empty: scala.collection.immutable.Nil.type = List()

scala> l.head
res22: String = Scala

scala>

scala>

scala> 1 to 5
res23: scala.collection.immutable.Range.Inclusive = Range 1 to 5

scala> i until 5
<console>:12: error: not found: value i
       i until 5
       ^

scala> 1 until 5
res25: scala.collection.immutable.Range = Range 1 until 5

scala> res25
res26: scala.collection.immutable.Range = Range 1 until 5

scala> val x = 1 to 5
x: scala.collection.immutable.Range.Inclusive = Range 1 to 5

scala> x
res27: scala.collection.immutable.Range.Inclusive = Range 1 to 5

scala> 1 to 20 by 4
res28: scala.collection.immutable.Range = inexact Range 1 to 20 by 4

scala> val tuple = (1, "Hello", false )
tuple: (Int, String, Boolean) = (1,Hello,false)

scala> tuple(0)
<console>:13: error: (Int, String, Boolean) does not take parameters
       tuple(0)
            ^

scala> tuple._1
res30: Int = 1

scala> tuple._2
res31: String = Hello

scala> tuple._3
res32: Boolean = false

scala> val tup = "t" -> "Scala"
tup: (String, String) = (t,Scala)

scala> tup._1
res33: String = t

scala> val x = 7
x: Int = 7

scala> if(x == 7) println("yes")
yes

scala> var x = 7
x: Int = 7

scala> while(x){
     | println(x)
     | x -= 1
     | }
<console>:13: error: type mismatch;
 found   : Int
 required: Boolean
       while(x){
             ^

scala> while(x > 0){
     | println(x)
     | x -= 1
     | }
7
6
5
4
3
2
1

scala> books
res37: Array[String] = Array(abc, def, Great Buddy)

scala> for(book <- books)println(book)
abc
def
Great Buddy

scala>

scala>

scala> for(book <- books)println(book)
abc
def
Great Buddy

scala> for(book <- books
     | if book.contains("Buddy")
     | )println(book)
Great Buddy

scala> 44 match {
     | case 44 => true
     | case _ => false
     | }
res41: Boolean = true

scala> 4 match {
     | case 44 => true
     | case _ => false
     | }
res42: Boolean = false

scala> books
res43: Array[String] = Array(abc, def, Great Buddy)

scala> for(book <- books
     | )yield book
res44: Array[String] = Array(abc, def, Great Buddy)

scala> book
res45: String = Scala

scala> books
res46: Array[String] = Array(abc, def, Great Buddy)

scala> var x = for(book <- books)yield book
x: Array[String] = Array(abc, def, Great Buddy)

scala> x.next()
<console>:13: error: value next is not a member of Array[String]
       x.next()
         ^

scala> x
res48: Array[String] = Array(abc, def, Great Buddy)

scala> var x = for(book <- books)yield book
x: Array[String] = Array(abc, def, Great Buddy)

scala>

scala>

scala>

scala>

scala>

scala>

scala>

scala> class Book
defined class Book

scala> new Book
res49: Book = Book@2c9d7ede

scala> new Book
res50: Book = Book@60880394

scala> new Book( val title: String )
<console>:1: error: illegal start of simple expression
new Book( val title: String )
          ^

scala> class Book( val title: String )
defined class Book

scala>

scala>

scala> new Book("Jungle book")
res51: Book = Book@517c30f

scala> val b = new Book("Jungle book")
b: Book = Book@78809dea

scala> b.title
res52: String = Jungle book

scala> b.title = "Good"
<console>:12: error: reassignment to val
       b.title = "Good"
               ^

scala> class Book( var title: String )
defined class Book

scala> b.title = "Good"
<console>:12: error: reassignment to val
       b.title = "Good"
               ^

scala> var b = new Book("Jungle book")
b: Book = Book@da3cab

scala> b.title = "Good"
b.title: String = Good

scala> val b = new Book("Jungle book")
b: Book = Book@1a0b9278

scala> b.title = "Good"
b.title: String = Good

scala>

scala> class Book(private var title: String )
defined class Book

scala> val b = new Book("Jungle book")
b: Book = Book@5e42c338

scala> b.title
<console>:13: error: variable title in class Book cannot be accessed in Book
       b.title
         ^

scala> class Book(private val title:String) {
     | def printBook(b: Book){
     | println(b.title)
     | }
     |
     | }
defined class Book

scala> val b = new Book("Tom X")
b: Book = Book@34a06e64

scala> b.printBook(b)
Tom X

scala>

scala>

scala> class Book(private val title:String) {
     | def printBook(){
     | print title
     | }
     | }
<console>:13: error: missing argument list for method print in object Predef
Unapplied methods are only converted to functions when a function type is expected.
You can make this conversion explicit by writing `print _` or `print(_)` instead of `pri
       print title
       ^
<console>:13: warning: postfix operator title should be enabled
by making the implicit value scala.language.postfixOps visible.
This can be achieved by adding the import clause 'import scala.language.postfixOps'
or by setting the compiler option -language:postfixOps.
See the Scaladoc for value scala.language.postfixOps for a discussion
why the feature should be explicitly enabled.
       print title
             ^

scala> class Book(private val title:String) {
     | def printBook(){
     | print this.title
<console>:3: error: ';' expected but 'this' found.
print this.title
      ^

scala>

scala>

scala>

scala> class Book(private val title:String) {
     | def printBook(){
     | print "Hello World"
<console>:3: error: ';' expected but string literal found.
print "Hello World"
      ^

scala> class Book(private val title:String) {
     | def printBook(){
     | println("Hello World")
     | }
     | }
defined class Book

scala> val b = new Book("Great Stuff")
b: Book = Book@6b366254

scala> b.printBook()
Hello World

scala> class Book(private val title:String) {
     | def printBook(){
     | println(title)
     | }
     | }
defined class Book

scala> val b = new Book("Great Stuff")
b: Book = Book@7b1ddbcf

scala> b.printBook()
Great Stuff

scala>
