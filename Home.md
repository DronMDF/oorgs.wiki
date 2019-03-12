Welcome to the oorgs wiki!

# Project conception.

All argument parsing library is very procedural.
How can look OOP argument parsing?

```c++
int main(int argc, char **argv)
{
    auto app = make_shared<oorgs::Application>(
        argc,
        argv,
        // Global options
        make_shared<oorgs::Option>('h', "host"),
        make_shared<oorgs::Option>('p', "port"),
        // Commands
        make_shared<oorgs::Command>('add', make_shared<AddCommand>()),
        make_shared<oorgs::Command>('remove', make_shared<RemoveCommand>()),
        make_shared<oorgs::Command>('pull', make_shared<PullCommand>())
    );

    app->run();
);
```

Commandline processing for global options.
All values store in option collection, and pass to Application specific commands classes.
Each command can specify locals options and positional args.

This is idea. 