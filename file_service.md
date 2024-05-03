# The `file_service` Submodule

This module is pretty small and is design for serializing and deserializing object to file.

It consists only of the class `FileService` and its two methods:

- `serialize_object(...)`
- `deserialize_object(...)`

This methods have a pretty self explanatory name, for further explanation read their documentation.

## Usage

Here are provided some usage examples. For saving an object I advise in using the `.ser` file extension, abbreviation of _serialized_.

That said, for serializing an object of this class:

![FileServiceUML](https://github.com/AlessandroMuscio/kibo_pgar_lib/assets/56693783/2ce0abd4-073e-4433-82a6-a17b0e0735a5)

You'll just need to do:

```python
person: Person = Person("Mario", "Rossi", datetime.date(1972, 11, 3))

kibo.FileService.serialize_object("save.ser", person)
```

Now in the root folder of your project you'll have a `save.ser` file. This is a binary file, is not meant to be read by humans, if you try to open it you'll just find gibberish. \
The opposite operation will be:

```python
person: Person = kibo.FileService.deserialize_object("save.ser")

print(person)
```

And you'll see your object printed in the terminal :)