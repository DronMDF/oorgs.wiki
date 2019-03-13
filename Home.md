Welcome to the oorgs wiki!

# Project conception.

All argument parsing library is very procedural.
How can look OOP argument parsing?

```c++
int main(int argc, char **argv)
{
    // This is a old procedural entry point
    // In this place we have unparsed command line
} 
```

In true OOP we shift entry point deeper to Object Oriented composition.
We can have some objects, each is entry point for specific arguments.

```c++
Command::run(const shared_ptr<Args> &args)
{
     // This is new, object oriented entry point.
     // We can have many such.
     // args - is is not only global and local command options
     // This can contain application settings from config or env
}
```