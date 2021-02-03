This page details how our testing framework is set up and suggests guidelines for how to write tests. Both S2VX and osu!framework inherently use NUnit for its testing structure. By specifying attributes to classes and functions, NUnit creates test suites to run.

# Running Tests
S2VX tests live inside the S2VX.Game.Tests project. You can run the tests by command line by using the `dotnet test` command either at the solution root or test project root.

You can run the tests in Visual Studio by using the Test Explorer (Ctrl+E, T).
![image](https://user-images.githubusercontent.com/3955187/106693057-879c6d00-658a-11eb-8075-e2a9ac73c512.png)

You can also debug tests in Visual Studio by placing breakpoints in your code, right clicking a test, then selecting Debug.
![image](https://user-images.githubusercontent.com/3955187/106693207-d5b17080-658a-11eb-806d-08791eb3af38.png)

# HeadlessTests


# VisualTests
Link to osu framework wiki pages


# Test Driven Development
Refactoring

# Naming Convention

# Test Structure
keep tests small
test structure arrange, act, assert

# Single Assert Per Test
