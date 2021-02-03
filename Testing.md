This page details how our testing framework is set up and suggests guidelines for how to write tests. Both S2VX and osu!framework inherently use NUnit for its testing structure. By specifying attributes to classes and functions, NUnit creates test suites to run.

# Running Tests
S2VX tests live inside the S2VX.Game.Tests project. You can run the tests by command line by using the `dotnet test` command either at the solution root or test project root. The GitHub pipeline executes on every push to ensure that new code is valid.

You can run the tests in Visual Studio by using the Test Explorer (Ctrl+E, T).

![image](https://user-images.githubusercontent.com/3955187/106693057-879c6d00-658a-11eb-8075-e2a9ac73c512.png)

In Visual Studio, you can also debug your code by placing breakpoints in your code, right clicking a test, then selecting Debug.

![image](https://user-images.githubusercontent.com/3955187/106693207-d5b17080-658a-11eb-806d-08791eb3af38.png)

# HeadlessTests
Headless tests are tests that use the NUnit hooks but do not use the osu!framework GUI. As we'll see, osu!framework has a nice visual testing GUI that lets you visually inspect and run tests. In contrast, headless tests run strictly in code.

You can read this simple [MSDN guide to NUnit](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-nunit) for a quick intro to NUnit and its syntax, followed by the [NUnit documentation](https://docs.nunit.org/articles/nunit/intro.html) for additional details. I'm not a NUnit expert by any means, nor do I expect us to be. I'll just present a simple snippet of one of our tests and briefly talk about its various parts:

```csharp
public class Validate_NoInputs {
    private Result Result;

    [SetUp]
    public void SetUp() {
        var result = ParameterValidator.Validate(null, "output.s2ry");
        Result = result;
    }

    [Test]
    public void IsNotSuccessful() =>
        Assert.IsFalse(Result.IsSuccessful);

    [Test]
    public void HasErrorMessage() =>
        Assert.AreEqual("2 or more inputs must be provided", Result.Message);
}
```

This test verifies that if no input is provided to the Validate function, the result is not successful and has an error message. Each function marked with a [Test] attribute denotes a test case. When a test case is run, a new instance of the outer class (e.g. Validate_NoInputs) is created and executes that [Test] function. A function marked with the [SetUp] block automatically runs before each [Test] is executed. You could avoid [SetUp] and the class structure entirely and just have separate [Test] functions, but I think it's valuable to promote code reuse, group related code, and keep a single assert per test. Contrast above with the below:

```csharp
[Test]
public void Validate_NoInputs_IsNotSuccessful() {
    var result = ParameterValidator.Validate(null, "output.s2ry");
    Assert.IsFalse(result.IsSuccessful);
}

[Test]
public void Validate_NoInputs_HasErrorMessage() {
    var result = ParameterValidator.Validate(null, "output.s2ry");
    Assert.AreEqual("2 or more inputs must be provided", result.Message);
}
```

# VisualTests
osu!framework

Link to osu framework wiki pages


# Test Driven Development
Refactoring

# Naming Convention

# Test Structure
keep tests small
test structure arrange, act, assert

# Single Assert Per Test
