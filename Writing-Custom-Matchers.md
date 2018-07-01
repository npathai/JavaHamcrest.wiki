Hamcrest comes bundled with lots of useful matchers, but you'll probably find that you need to create your own from time to time to fit your testing needs. This commonly occurs when you find a fragment of code that tests the same set of properties over and over again (and in different tests), and you want to bundle the fragment into a single assertion. By writing your own matcher you'll eliminate code duplication and make your tests more readable!

Let's write our own matcher for testing if a `double` value has the value `NaN` (not a number). This is the test we want to write:

``` java
public void testSquareRootOfMinusOneIsNotANumber() { 
  assertThat(Math.sqrt(-1), is(notANumber()));
}
```
And here's the implementation:

```java 
package org.hamcrest.examples.tutorial;

import org.hamcrest.Description; 
import org.hamcrest.Factory; 
import org.hamcrest.Matcher; 
import org.hamcrest.TypeSafeMatcher;

public class IsNotANumber extends TypeSafeMatcher {

  @Override
  public boolean matchesSafely(Double number) { 
    return number.isNaN(); 
  }

  public void describeTo(Description description) { 
    description.appendText("not a number");
  }

  @Factory 
  public static Matcher notANumber() {
   return new IsNotANumber();
  }

} 
```

The `assertThat` method is a generic method which takes a `Matcher` parameterized by the type of the subject of the assertion. We are asserting things about `Double` values, so we know that we need a `Matcher<Double>`.

For our `Matcher` implementation it is most convenient to subclass `TypeSafeMatcher`, which does the _cast_ to a `Double` for us. We need only implement the `matchesSafely` method - which simply checks to see if the `Double` is `NaN` - and the `describeTo` method - which is used to produce a failure message when a test fails. Here's an example of how the failure message looks:

```java
assertThat(1.0, is(notANumber()));
```

fails with the message

```java
java.lang.AssertionError: Expected: is not a number got : <1.0>
```

The third method in our matcher is a convenience factory method. We statically import this method to use the matcher in our test:

``` 
import static org.hamcrest.MatcherAssert.assertThat; 
import static org.hamcrest.Matchers.*;
import static org.hamcrest.examples.tutorial.IsNotANumber.notANumber;

import junit.framework.TestCase;

public class NumberTest {

  public void testSquareRootOfMinusOneIsNotANumber() { 
    assertThat(Math.sqrt(-1), is(notANumber()));
  }
} 
```

Even though the `notANumber` method creates a new matcher each time it is called, you should not assume this is the only usage pattern for your matcher. Therefore you should make sure your matcher is _stateless_, so a single instance can be reused between matches.