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

scala>

scala>

scala>

scala>

scala> class Book(var title:String, var ISBN: Int){
     | def this(title:String){
     | this(title,666)
     | }
     | def this(){
     | this("Scala")
     | this.ISBN = 888
     | }
     | }
defined class Book

scala> new Book("Great Guy",88)
res57: Book = Book@5a7409e2

scala> val b = new Book("Great Guy",88)
b: Book = Book@98f136c

scala> val c = new Book("Great Guy")
c: Book = Book@7bef169a

scala> c.ISBN
res58: Int = 666

scala> val d = new Book()
d: Book = Book@415c1063

scala> def myMethod():String = "Good"
myMethod: ()String

scala> def foo(a:Int):String = a.toString
foo: (a: Int)String

scala> foo(5)
res59: String = 5

scala> def multfun(a:Int,b:Boolean):String = if(b) a.toString else "false"
multfun: (a: Int, b: Boolean)String

scala> multfun(11,true)
res60: String = 11

scala> multfun(11,false)
res61: String = false

scala> def largest(as: Int*): Int = as.reduceLeft((a,b) => a max b
     | )
largest: (as: Int*)Int

scala> largest(6,9)
res62: Int = 9

scala> largest(6,9,8,60)
res63: Int = 60

scala> def f(a:Int,b:Int): Int = a max b
f: (a: Int, b: Int)Int

scala> f(5,8)
res64: Int = 8

scala> 5 max 8
res65: Int = 8

scala> abstract class Base{
     | def thing:String
     | }
defined class Base

scala> new Base()
<console>:13: error: class Base is abstract; cannot be instantiated
       new Base()
       ^

scala> class One extends Base {
     | def thing = "Hello World"
     | }
defined class One

scala> new One()
res67: One = One@20f3c9e4

scala> val n  = new One()
n: One = One@7dbee2b6

scala> n.thing
res68: String = Hello World

scala>

scala>

scala>

scala> class Two extends One{
     | override val thing = ( new java.util.Data).toString
     | }
<console>:13: error: type Data is not a member of package java.util
       override val thing = ( new java.util.Data).toString
                                            ^

scala> class Two extends One{
     | override val thing = "Great World"
     | }
defined class Two

scala> val t = new Two()
t: Two = Two@4d4bad5a

scala> t.thing
res69: String = Great World

scala> def fun():String = {"Good"}
fun: ()String

scala> fun()
res70: String = Good

scala> val f:String = {
     | val d = 6
     | d.toString()
     | }
f: String = 6

scala> f
res71: String = 6

scala> val g: String = {() => "Hello"}
<console>:11: error: type mismatch;
 found   : () => String
 required: String
       val g: String = {() => "Hello"}
                           ^

scala> val g: String = {"Hello"}
g: String = Hello

scala> g
res72: String = Hello

scala> g()
<console>:13: error: not enough arguments for method apply: (index: Int)Char in class StringOps.
Unspecified value parameter index.
       g()
        ^

scala> g()
<console>:13: error: not enough arguments for method apply: (index: Int)Char in class StringOps.
Unspecified value parameter index.
       g()
        ^

scala>

scala> val g = (a,b) => a max b
<console>:12: error: missing parameter type
       val g = (a,b) => a max b
                ^
<console>:12: error: missing parameter type
       val g = (a,b) => a max b
                  ^

scala> val g = {(a,b) => a max b}
<console>:12: error: missing parameter type
       val g = {(a,b) => a max b}
                 ^
<console>:12: error: missing parameter type
       val g = {(a,b) => a max b}
                   ^

scala> val g = {(a:Int,b:Int) => a max b}
g: (Int, Int) => Int = $$Lambda$1322/107969734@2bcbc231

scala>

scala>

scala> g(5,9)
res75: Int = 9

scala>

scala> def fun(my_func,a,b):Int = { myfunc(a,b) }
<console>:1: error: ':' expected but ',' found.
def fun(my_func,a,b):Int = { myfunc(a,b) }
               ^

scala> def fun( (a:Int,b:Int) => Int ,a:Int,b:Int):Int = { myfunc(a,b) }
<console>:1: error: identifier expected but '(' found.
def fun( (a:Int,b:Int) => Int ,a:Int,b:Int):Int = { myfunc(a,b) }
         ^

scala>

scala>

scala>

scala> def nano() ={
     | println("Hello World")
     | System.nanoTime
     | }
nano: ()Long

scala> nano()
Hello World
res76: Long = 93956748630254

scala> nano()
Hello World
res77: Long = 93958882965341

scala> def func( t:=>Long) = {
<console>:1: error: ':' expected but identifier found.
def func( t:=>Long) = {
           ^

scala> def func( t:=> Long): Long = {
<console>:1: error: ':' expected but identifier found.
def func( t:=> Long): Long = {
           ^

scala> def func( t :=> Long): Long = {
<console>:1: error: ':' expected but identifier found.
def func( t :=> Long): Long = {
            ^

scala> def func( t : => Long): Long = {
     |
     |
You typed two blank lines.  Starting a new command.

scala>

scala> def f(a: ()=> Long ) = {
     | a()
     | }
f: (a: () => Long)Long

scala> f(nano)
<console>:14: warning: Eta-expansion of zero-argument method values is deprecated. Did you intend to w
       f(nano)
         ^
Hello World
res78: Long = 94172904241779

scala>

scala>

scala> def f(a: (Int,Int)=> Int ) = {
     | println(a(5,6))
     | }
f: (a: (Int, Int) => Int)Unit

scala> val v = {(a:Int,b:Int)=> a max b}
v: (Int, Int) => Int = $$Lambda$1330/734461922@5536a40d

scala> f(v)
6

scala> def toUpperCaseFunc(f: (String) => String, s:String) = {
     | f(s)
     | }
toUpperCaseFunc: (f: String => String, s: String)String

scala> toUppercaseFunc( (s:String)=>s.toUpperCase(), "hello")
<console>:12: error: not found: value toUppercaseFunc
       toUppercaseFunc( (s:String)=>s.toUpperCase(), "hello")
       ^

scala> toUpperCaseFunc( (s:String)=>s.toUpperCase(), "hello")
res81: String = HELLO

scala>
