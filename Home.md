# Welcome to the futils wiki!
This Wiki is aimed at anyone wanting to use one of my utilities. It described the different sub-projects I made and why they are designed the way they are. Usually futils come in with a single, easy to use interface.

## Render

I got tired of redesigning a way to use a graphic library each time I started a new project. The futils::render class allows the developper to use different graphic libraries (see list below) the same way.

|Library|Platform|Status|
|---	|---	|---	|
|   NCurses	| Unix	| In Progress...  	|
|   SFML	|   CrossPlatform	| In Progress...  	|
|   Ogre3D	| CrossPlatform  	| In Progress...  	|

### Interface

```c++
    class   IRender
    {
    public:
        render(std::string const &library);
        ~render();

        void        openWindow() = 0;
        void        closeWindow() = 0;
        void        createSubWindow() = 0;
        void        deleteSubWindow() = 0;
```
