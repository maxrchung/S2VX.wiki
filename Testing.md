This page details how our testing framework is set up and suggests guidelines for how to write tests. Both S2VX and osu!framework inherently use NUnit for its testing structure. By specifying attributes to classes and functions, NUnit creates test suites to run.

# Running Tests
S2VX tests live inside the S2VX.Game.Tests project. You can run the tests by command line by using the `dotnet test` command either at the solution root or test project root.

You can also run the tests in Visual Studio by using the Test Explorer (Ctrl+E, T).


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
