We have started our adventure by fooling around with the creation of characters, using _finite state machines_. While it's good fun to see those characters _live_ it's now time to consider what is required in order to build our text adventure game.

I will try here to define the basic features we need. We need to start small and add new features rather than drown under too many details.

## Core feature
Our hero needs to be able to move around. There has to be some concepts of **location**. For each location there should be a **description** to explain to the player what his environment is. There is also a need for a way to allow him to travel to another location from where he is.

This could already be our first goal. There is no end of game condition yet. Our hero would wander endlessly in a few locations.

## Game structure

### Main loop
As in most games, we will need some sort of infinite loop consisting of three steps:

1. Read and process the player inputs
2. Update the world
3. Render the game

Player inputs are retrieved through the `input` function which is blocking. So we need to be careful with the order in which we executes these three steps. At the beginning of the game, it's obvious we need to decide on a starting location, display some information to the player like the location description and where he can go from here and then wait for his input.

We could temporarily create a command which would exit the game. This would prove useful during the development.

### Objects relationship
What objects would we need? It seems we need a `Location` object. What are its responsibilities?

- Hold a description of itself
- Hold a sequence of other `Location` the player can visit from here

Then we need a `Player` object. What are its responsibilities? 

- At the moment it only needs to know where it is located. 
- It needs to be able to move to another location provided it can get there from where it stands.

## Unit tests

Our code should be tested. I would suggest we use pytest for that. Tests would be located in a separate folder named `test`.

It's sometimes tricky to test parts of the code where you need to simulate player inputs or to check for the proper output on the screen. In pytest, there are two *fixtures* that allow you to *mock* the input and to intercept *stdout* for your test. The first one is called [monkeypatch](https://docs.pytest.org/en/latest/monkeypatch.html). It allows to temporarily replace a function with something else. In our case, it would be a function which just returns a pre-defined string for simulating player input. Here is a small example:

```python
def ask_name():
    name = input("Enter your name: ")
    return name.lower()

def test_ask_name(monkeypatch):
    monkeypatch.setitem(__builtins__, 'input', lambda x: "Dan")
    output = ask_name()
    assert output == "dan"
```
We replace `__builtins__.input` with a lambda function which takes one argument and returns the string `"Dan"`. When we call the `ask_name()` function, `input` will actually call the lambda function instead of the regular `input` function. We can then test for the function output. As soon as we leave the test, the `input` function is restored to its default behaviour.

The second one is [capsys](https://docs.pytest.org/en/3.1.1/capture.html) which allows to capture both stdout and stderr. Here is an example:

```python
def display_name(name):
    print("Glad to see you {}!".format(name.capitalize()))

def test_display_name(capsys):
    name = "daniel"
    display_name(name)
    out, err = capsys.readouterr()
    assert out == "Glad to see you Daniel!\n"
```

When calling `capsys.readouterr()` we receive a tuple with the content of stdout and stderr captured up to this point. The capturing doesn't stop so you can call later on `capsys.readouterr()` to retrieve more text.