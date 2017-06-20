# Setup

## Prerequisites
1. Download the current version of Pluto and extract it to a directory of your choice. The current snaphot can be [found here](https://github.com/RandomCodeOrg/ENetFramework/raw/master/dist/RandomCodeOrg.Pluto-SNAPSHOT.zip).
2. Create a new console application using your favorite IDE (e.g. Visual Studio, Xamarin, ...)
3. Run the following command in your "Package Manager Console"
```powershell
Install-Package RandomCodeOrg.ENetFramework
```
or install the package "RandomCodeOrg.ENetFramework" using the graphical package manager.

## Configure your application
1. The project you have created should contain a single class (usually named 'Program'). Open it up
and make it inherit from `ENetFrameworkApplication` (Namespace: `RandomCodeOrg.ENetFramework`).
2. Use the main method to create an instance of the current class and call the instance method `Start(string[])`.
Your class should now look similar to this:
```cs
using RandomCodeOrg.ENetFramework;


namespace RandomCodeOrg.TestApp {
    class Program : ENetFrameworkApplication {

        static void Main(string[] args) {
            new Program().Start(args);
        }
    }

}
```





