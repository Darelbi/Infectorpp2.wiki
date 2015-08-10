Inspiration for Infectorpp came from a [Lightweight IoC Container for Unity3D (C#)](https://github.com/sebas77/Lightweight-IoC-Container-for-Unity3D). Most things I learned about IoC containers are from author of that container:

[Article Part 1](http://www.sebaslab.com/ioc-container-for-unity3d-part-1/)

[Article Part 2](http://www.sebaslab.com/ioc-container-for-unity3d-part-2/)

Note that the same author created a new framework:

[Svelto](https://github.com/sebas77/Svelto) (still C# dependency injection for Unity3D), wich is my choice for developing games with Unity3D (and it makes a big difference, even on small projects).


------


I quickly created a C++ prototype in Summer 2013
[Infectorpp1](https://code.google.com/p/infectorpp/) (on googlecode) and it received immediatly some attention.

I took some time (well almost 2 years) to meditate about Dependency Injection in C++. The clue is that C++ is a total different language from C#, so most things don't apply or needed rethinking. After collecting user feedback I finally came up with the core features for Infectorpp2.

Note that in no way I pretend to make the silver bullet. I created a simple framework that is easy to modify (note that it is deliberately not "extensible", you have to modify source code) and allow to do great things with minimum effort (great things != all things).

Less code is generally better, when you focus on few key features you have the chance to create a more effective application (if you are searching for a DI framework you are already searching for better and more maintainable code) with better API.

-------

In the meanwhile 2 frameworks made their way mimicking most features from [Ninject](http://www.ninject.org/). While I appreciate the effort (I can't understand what their code do, and I like to think to be a "C++ expert") to provide something equivalent to managed languages, I think those 2 frameworks missed the chance to create something more "c++ shaped". I tried to use them in my projects for a while, but suddendly I found myself spending more time debuggin the Dependency Injection part more often than code of my applications. This revived in me the interested in continuing my own solution that's why I started Infectorpp2.


