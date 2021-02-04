This page details how our testing framework is set up and lists guidelines for how to write tests.

Both S2VX and osu!framework inherently use NUnit for its testing framework. By adding special attributes to classes and functions, NUnit creates test suites to run.

# Running Tests
S2VX tests live inside the S2VX.Game.Tests project. You can run the tests by command line using the `dotnet test` command either at the solution root or test project root. The GitHub pipeline executes this command on every push to ensure that new code is valid.

You can run the tests in Visual Studio by using the Test Explorer (Ctrl+E, T).

![image](https://user-images.githubusercontent.com/3955187/106693057-879c6d00-658a-11eb-8075-e2a9ac73c512.png)

In Visual Studio, you can also debug your code by placing breakpoints in your code, right clicking a test, then selecting Debug.

![image](https://user-images.githubusercontent.com/3955187/106703090-5ded4100-659e-11eb-8ba7-e09a1f65fc44.png)

# HeadlessTests
Headless tests are tests that use the NUnit hooks but do not use the osu!framework GUI. As we'll see in the next section, osu!framework has a nice visual testing GUI that lets you visually inspect and run tests. In contrast, headless tests run only in code.

You can read this simple [MSDN guide to NUnit](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-nunit) for a quick intro to NUnit and its syntax, followed by the [NUnit documentation](https://docs.nunit.org/articles/nunit/intro.html) for additional details. I'm not a NUnit expert by any means, but I'll present a simple snippet of one of our tests and briefly talk about its various parts. This test verifies that if no input is provided to the Validate function, the result is not successful and has an error message.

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

Each function marked with a [Test] attribute denotes a test case. When a test case is run, a new instance of the outer class (e.g. Validate_NoInputs) is created and executes that [Test] function. A function marked with the [SetUp] block automatically runs before each [Test] is executed. You could avoid [SetUp] and the class structure entirely and just have separate [Test] functions, but I think it's valuable to promote code reuse, group related code, and keep a single assert per test. Contrast the above with this:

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
osu!framework has a testing framework that presents a nice GUI for you to execute tests visually and test your Drawable components. Read their [Development and Testing wiki page](https://github.com/ppy/osu-framework/wiki/Development-and-Testing) for a short intro to some of its perks.

When you run the S2VX.Game.Tests project, it brings up this view:

![image](https://user-images.githubusercontent.com/3955187/106696168-02688680-6591-11eb-80e7-68f6857acf44.png)

The program fetches all TestScenes in the project and presents them in this interactive interface. The GUI should be pretty intuitive to use. You can run each test individually and at different speeds. You can also take advantage of the dynamic compilation if you set up your environment correctly, although I haven't had much luck with this. 

Each visual test is written in a structure similar to the following. This test adds a CommandPanelInputBar into the testing container, selects the first input, tabs to the next input, and asserts that focus shifts to the next input.

```csharp
public class CommandPanelInputBarTests : S2VXTestScene {
    private CommandPanelInputBar InputBar { get; set; }

    [Test]
    public void Tab_FocusOnFirstInput_ShiftsFocusToNextInput() {
        AddStep("Create add input bar", () => Add(InputBar = CommandPanelInputBar.CreateAddInputBar()));
        AddStep("Focus start time input", () => InputManager.ChangeFocus(InputBar.TxtStartTime));
        AddStep("Press tab", () => InputManager.PressKey(Key.Tab));
        AddAssert("Shifts focus to next input", () => InputBar.TxtEndTime.HasFocus);
    }
}
```

Of important note, you must extend the outside class (CommandPanelInputBarTests) from S2VXTestScene for things to work properly. Each test scene shows up as a new tab in the test GUI. S2VXTestScene extends from the osu!framework's default TestScene and adds a bit of extra functionality by constraining its content within a square shape. If you just used the normal TestScene, things would be stretched too wide trying to fit the rectangle view.

Furthermore, the S2VXTestScene gives you several hooks into the osu!framework. This includes the InputManager, that allows you to manually enter key strokes and mouse actions, and AddStep/AddAssert, that execute testing steps. When writing visual tests, always try to use the AddStep/AddAssert for every section of your test case. This lets you carefully step through the test in the testing GUI, and, probably more importantly, ensure correct execution order for the test and framework. Consider this example that verifies that the AddInputBar's button icon is the FontAwesome Save.

```csharp
private CommandPanelInputBar InputBar { get; set; }

[Test]
public void CreateAddInputBar_EditInputBar_IsSave() {
    AddStep("Create add input bar", () => Add(InputBar = CommandPanelInputBar.CreateAddInputBar()));
    var iconButton = InputBar.BtnSave as IconButton;
    AddAssert("Is save", () => iconButton.Icon.Equals(FontAwesome.Solid.Save));
}
```

There's an issue with this test. The problem when you run this is that iconButton is always null. This is because, notice, the AddStep() parameters take in an anonymous function. This function isn't executed immediately. It gets scheduled at a later time when osu!framework is ready. As a result, InputBar is null when you try and access it since the previous step hasn't run yet. You should refactor this to something like this:

```csharp
private CommandPanelInputBar InputBar { get; set; }

[Test]
public void CreateAddInputBar_EditInputBar_IsSave() {
    AddStep("Create add input bar", () => Add(InputBar = CommandPanelInputBar.CreateAddInputBar()));
    IconButton iconButton = null;
    AddStep("Get icon button", () => iconButton = InputBar.BtnSave as IconButton);
    AddAssert("Is save", () => iconButton.Icon.Equals(FontAwesome.Solid.Save));
}
```

Or this:

```csharp
private CommandPanelInputBar InputBar { get; set; }

[Test]
public void CreateAddInputBar_EditInputBar_IsSave() {
    AddStep("Create add input bar", () => Add(InputBar = CommandPanelInputBar.CreateAddInputBar()));
    AddAssert("Is save", () => (InputBar.BtnSave as IconButton).Icon.Equals(FontAwesome.Solid.Save));
}
```

# Test Driven Development

Following the spirit of Test Driven Development, we should try and prototype and write tests within the testing project first, then make changes in the main S2VX project. For the sake of making forward progress, I don't think we need to go through all our old code and write retroactive tests, just keep a testing spirit going forward and write tests for any new bugs and features. Inevitably, this will circle back to touch our old code.

We'll probably find that we have a lot of components that are way too big. I imagine it will be hard to test some of our screens that have a ton of audio, story, UI, etc. dependencies. If we find areas like these, it's time to think about refactoring and breaking up these components to be reasonably testable.

# Naming Convention

Test cases should follow this naming scheme, broken up into 3 parts: FunctionToTest_ConditionsForTest_ExpectedResultFromTest, for example, Validate_ValidParameters_IsSuccessful and Validate_ValidParameters_HasEmptyMessage. If you're having trouble naming something, try adding an implicit With and It in your head so it sounds like this: Validate_WithValidParameters_ItIsSuccessful. 

This naming can be rather verbose, but it clearly identifies what a test is doing and exactly what is expected. If this test fails, you can very quickly go to the corresponding function, understand the conditions it was ran, and what was supposed to happen.

For Visual Tests, you need to provide a description for each step that is run. I've started this convention of just capitalizing the first character:

```csharp
AddStep("Create add input bar", () => Add(InputBar = CommandPanelInputBar.CreateAddInputBar()));
AddStep("Focus start time input", () => InputManager.ChangeFocus(InputBar.TxtStartTime));
AddStep("Press tab", () => InputManager.PressKey(Key.Tab));
AddAssert("Shifts focus to next input", () => InputBar.TxtEndTime.HasFocus);
```

# Test Structure

Tests should be written as small and granular as possible. This will help us quickly identify the exact error when a test fails. Each test should follow this pattern, in this order, only once: arrange, act, and assert. For example:

```csharp
// Arrange
AddStep("Create add input bar", () => Add(InputBar = CommandPanelInputBar.CreateAddInputBar()));

// Act
AddStep("Focus start time input", () => InputManager.ChangeFocus(InputBar.TxtStartTime));
AddStep("Press tab", () => InputManager.PressKey(Key.Tab));

// Assert
AddAssert("Shifts focus to next input", () => InputBar.TxtEndTime.HasFocus);
```

If you see a test with multiple arrange, act, and assert blocks, try rearranging it or split it off into separate tests.

# Single Assert Per Test
Finally, this can be rather opinionated, but I believe to write a test and convey expectations as clearly as possible, there should only be one assert statement in the test case. Any shared code should be moved to a [SetUp] block or helper function. For Visual Tests, note that you can't create nested S2VXTestScene classes since only top level S2VXTestScenes show up in the test GUI.

Taking our first example, you can refactor this block:

```csharp
[Test]
public void Validate_NoInputs_HasError() {
    var result = ParameterValidator.Validate(null, "output.s2ry");
    Assert.IsFalse(result.IsSuccessful);
    Assert.AreEqual("2 or more inputs must be provided", result.Message);
}
```

Into this:

```csharp
private Result Validate_NoInputs() =>
    return ParameterValidator.Validate(null, "output.s2ry");

[Test]
public void Validate_NoInputs_IsNotSuccessful() =>
    Assert.IsFalse(Validate_NoInputs().IsSuccessful);

[Test]
public void Validate_NoInputs_HasErrorMessage() =>
    Assert.AreEqual("2 or more inputs must be provided", Validate_NoInputs().Message);
```

Or this:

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
