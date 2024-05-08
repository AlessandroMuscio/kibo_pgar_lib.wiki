# The `input_data` Submodule

This module is designed for taking inputs from the user. So whatever you need to strings or integers input this module is for that, while also providing error detection and messages to the user in case something goes wrong, or he does something wrong.

## Usage

The methods provided by the `InputData` class are:

- `read_string`
- `read_non_empty_string`
- `read_char`
- `read_yes_or_no`
- `read_integer`
- `read_integer_with_minimum`
- `read_integer_with_maximum`
- `read_integer_between`
- `read_float`
- `read_float_with_minimum`
- `read_float_with_maximum`
- `read_float_between`

The names of the methods are already self explanatory plus, they provided extensive documentation, but let's see some examples.

For reading a string that can't be empty you'll simply do:

```python
user_input: str = kibo.InputData.read_non_empty_string("What do you want for dinner? ", True)
```

The `True` at the end will let the user only insert alphanumeric characters, so only the letters of the alphabet plus the digits from 0 to 9. The above will give the following output and, as you can see, if I try to leave it **empty** or give **not** alphanumeric characters, it'll give an error:

**TODO**: *insert image*

Let's look at another example, this time we want to ask the user something, accepting only yes or no as an answer. If the user answers anything that is not 'Y', 'y' or '' (*empty string*) it will be treated as a no.

```python
print(kibo.InputData.read_yes_or_no("Will you have dinner tonight"))
```

![input_data-02](https://github.com/AlessandroMuscio/kibo_pgar_lib/assets/56693783/14e89007-d627-4f43-bc4c-e06c2a645513)
