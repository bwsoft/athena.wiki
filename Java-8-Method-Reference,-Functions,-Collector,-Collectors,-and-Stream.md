## Content

* [Method Reference](#method_ref)
* [Functions] (#functions)
* [Stream] (#stream)

## Method Reference <a name="method_ref"/>

See also [https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html] (https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html).

There are four kinds of method references:

Kind       |        Example
-----------|-----------
Reference to a static method | ContainingClass::staticMethodName
Reference to an instance method of a particular object | containingObject::instanceMethodName
Reference to an instance method of an arbitrary object of a particular type | ContainingType::methodName
Reference to a constructor | ClassName::new

## Functions <a name="functions"/>

**interface java.util.function.Function<T,R>**

_Description:_ Take an input argument of type T and return a value of type R.

Method: 

* R apply(T t)

Default methods:

* default <V> Function<T,V> andThen(Function<? super R, ? extends V> after); // relax after to apply to a lower bound on the input parameter.
* default <V> Function<V,R> compose(Function<? super V, ? extends T> before);

**interface java.uti.function.Predicate<T>**

_Description:_ Take an input argument of type T and apply the test.
    
Method: 
        
* boolean test(T t)
    
Default methods:

* default Predicate<T> and(Predicate<? super T> other); // apply this test followed by the test of the other.
* default Predicate<T> or(Predicate<? super T> other); // apply this test followed by the test of the other if not true
* default Predicate<T> negate(); // apply this test and reverse true/false.

```
public class Main {

  public static void main(String[] args) {
    Predicate<String> i  = (s)-> s.length() > 5;
    
    System.out.println(i.negate().test("abcdefg")); // return false
  }
}
```
* static <T> Predicate<T> isEqual(Object target); // Use Object.equals() to test if the T and the target are the same.

```
public class Main {

  public static void main(String[] args) {
    Predicate<String> i  = Predicate.isEqual("asdf");
    
    System.out.println(i.test("abde")); // return false
  }
}
```

**interface java.util.function.Supplier<T>**

_Description:_ Return an object of type T.
    
Method: 
        
* T get();

**interface java.util.function.BiConsumer<T,U>**

_Description:_ Take an action on two arguments of type T and U.
    
Method: 
        
* void accept(T t, U u);
    
Default methods:
        
* default BiConsumer<T,U> andThen(BiConsumer<? super T, ? super U> after);

```
    List<String> stringList = stringStream.collect(ArrayList::new, ArrayList::add, ArrayList::addAll);
```

**interface java.util.function.BinaryOperator<T>**

_Description:_ It is BiFunction(T,T,T) in nature. It is an operation on two arguments of the same type to produce a result of the same type.
    
Method: 
        
* T apply(T t, T t)

## Stream <a name="stream"/>

**interface java.util.stream.Collector<T,A,R>**

A mutable reduction operation that accumulates input elements into a mutable result container, optionally transforming the accumulated result into a final representation after all input elements have been processed. A Collector is specified by four functions that work together to accumulate entries into a mutable result container, and optionally perform a final transform on the result. They are:

1. creation of a new result container (supplier())
1. incorporating a new data element into a result container (accumulator())
1. combining two result containers into one (combiner())
1. performing an optional final transform on the container (finisher())

The associativity constraint says that splitting the computation must produce an equivalent result. That is, for any input elements t1 and t2, the results r1 and r2 in the computation below must be equivalent:

```
     A a1 = supplier.get();
     accumulator.accept(a1, t1);
     accumulator.accept(a1, t2);
     R r1 = finisher.apply(a1);  // result without splitting

     A a2 = supplier.get();
     accumulator.accept(a2, t1);
     A a3 = supplier.get();
     accumulator.accept(a3, t2);
     R r2 = finisher.apply(combiner.apply(a2, a3));  // result with splitting
```
  
Type Parameters:

* T - the type of input elements to the reduction operation
* A - the mutable accumulation type of the reduction operation (often hidden as an implementation detail)
* R - the result type of the reduction operation 

**java.util.stream.Collectors**

Methods:
        
* static <T> Collector<T,?,List<T>> toList()
* static <T,K,U> Collector<T,?,Map<K,U>> toMap(Function<? super T,? extends K> keyMapper, Function<? super T,? extends U> valueMapper)
* static <T,K,U> Collector<T,?,ConcurrentMap<K,U>> toConcurrentMap(Function<? super T,? extends K> keyMapper, Function<? super T,? extends U> valueMapper)
* static <T,K> Collector<T,?,Map<K,List<T>>> groupingBy(Function<? super T,? extends K> classifier)

**java.util.stream.Stream<T>**

_Description:_ It aggregates elements via map, sort, reduce, match, find, filter and pipelines (return a new stream after the aggregation) the outcomes. It supports the internal iteration via forEach.

Methods:

* <R> Stream<R> map(Function<? super T, ? extends R> mapper) // apply a mapper to convert the stream to a stream of R.
* Stream<T> filter(Predicate<? super T> predicate) // Returns a stream consisting of the elements of this stream that match the given predicate.
* <R> R collect(Supplier<R> supplier, BiConsumer<R,? super T> accumulator, BiConsumer<R,R> combiner) // finisher