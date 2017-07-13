# Render

Render is a Futils providing easy rendering from NCurses to Ogre3D.
Using Futils::Render allows you to quickly output to the screen without any knowledge of the core fundamentals of each library it can use.

## Overview

Here is the main interface. For detailed informations, see documentation below.

```c++
class IRender
{
public:
    virtual ~IRender() {}
    
    virtual void                        quickStart();
    virtual std::unique_ptr<IWindow>    requireModuleWindow();
    virtual std::unique_ptr<ISound>     requireModuleSound();
    virtual std::unique_ptr<IGui>       requireModuleGui();
    virtual std::unique_ptr<IUserInput> requireModuleUserInput();
    virtual std::unique_ptr<IConfig>    requireModuleConfig();
    virtual std::unique_ptr<IScene>     requireModuleScene();
    virtual std::unique_ptr<IConsole>   requireModuleConsole();
    virtual void                        shutdown();  
};
```

As you can see, the interface gives you ownership of the required modules. You do not need to delete them as they are held in smart pointers. The choice is to divide the interface in different modules each specialised in one aspect of a graphical program (Window, sound, gui, inputs...).

## Modules

### Window

The Window Module allows you to open and close windows. All libraries are multi-window (even that damned NCurses, it will open a new term).

```c++
class IWindow()
{
    public:
    virtual ~IWindow() {}
    
    virtual void                open() = 0;
    virtual void                close();
    virtual void                setWidth();
    virtual void                setHeight();
    virtual void                setName();
    virtual int                 getWidth();
    virtual int                 getHeight();
    virtual std::string const   &getName() const;
    virtual void                setRefreshRate(futils::Range);
    virtual futils::Range const &getRefreshRate();
};
```

### Sound

The Sound Module makes it very easy to control music and sound effects.

```c++
class ISound()
{
    public:
    virtual ~ISound() {}
    
    virtual void                play(std::string const &label) = 0;
    virtual void                stopAll();
    virtual void                stop(std::string const &label);
    virtual void                registerSound(std::string const &label, std::string const &file);
    virtual void                unregisterSound(std::string const &label);
    virtual void                unregisterAll();
    virtual void                loop(std::string const &label, int times = -1);
};
```