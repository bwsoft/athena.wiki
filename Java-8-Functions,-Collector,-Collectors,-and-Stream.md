**interface java.util.function.Function<T,R>**

    Description: 
        Take an input argument of type T and return a value of type R.
    Method: 
        R apply(T t)
    Default methods:
        default <V> Function<T,V> andThen(Function<? super R, ? extends V> after); // relax after to apply to a lower bound on the input parameter.
        default <V> Function<V,R> compose(Function<? super V, ? extends T> before);

**interface java.uti.function.Predicate<T>**

    Description: 
        Take an input argument of type T and apply the test.
    Method: 
        boolean test(T t)
    Default methods:
        default Predicate<T> and(Predicate<? super T> other); // apply this test followed by the test of the other.
        default Predicate<T> or(Predicate<? super T> other); // apply this test followed by the test of the other if not true
        default Predicate<T> negate(); // apply this test and reverse true/false.
```
public class Main {

  public static void main(String[] args) {
    Predicate<String> i  = (s)-> s.length() > 5;
    
    System.out.println(i.negate().test("abcdefg")); // return false
  }
}
```
        static <T> Predicate<T> isEqual(Object target); // Use Object.equals() to test if the T and the target are the same.
```
public class Main {

  public static void main(String[] args) {
    Predicate<String> i  = Predicate.isEqual("asdf");
    
    System.out.println(i.test("abde")); // return false
  }
}
```

**interface java.util.function.Supplier<T> **

    Description: 
        Return an object of type T.
    Method: 
        T get();

** interface java.util.function.BiConsumer<T,U> **

    Description: 
        Take an action on two arguments of type T and U.
    Method: 
        void accept(T t, U u);
    Default methods:
        default BiConsumer<T,U> andThen(BiConsumer<? super T, ? super U> after);

```
    List<String> stringList = stringStream.collect(ArrayList::new, ArrayList::add, ArrayList::addAll);
```

** interface java.util.function.BinaryOperator<T> **

    Description: 
        It is BiFunction(T,T,T) in nature. It is an operation on two arguments of the same type to produce a result of the same type.
    Method: 
        T apply(T t, T t)



