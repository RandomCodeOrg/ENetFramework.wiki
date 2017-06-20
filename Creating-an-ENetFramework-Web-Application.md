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
            new Program().Start(args); // This will redirect the runtime arguments
        }
    }

}
```

If you would run your project at this stage, you would see a console window appear and immediately disappear. That's because ENetFranework applications are ment to be deployed on an application server. The `ENetFrameworkApplication` class, we used in the previous step, serves as a tool to fire up such an application server. This enables you to run your application straight from your IDE - even in debug mode. The framework is designed to be implementation independent, which means that your application could be deployed to every specification compliant application server.

Because of this we need to provide some information about the application server we want to use. To do so

3. Open your project configuration (within your IDE)
4. Specify the following command line arguments within the debug configuration section.
```
-Container RandomCodeOrg.Pluto -ContainerPath <YOUR_PLUTODIR> -RemoteLoading
```
![Screenshot Project Configuration](https://github.com/RandomCodeOrg/ENetFramework/blob/doc/images/debugconfig.PNG?raw=true)


`YOUR_PLUTODIR` is the path to the directory containing the executables for the Pluto application server you downloaded during the 'Prerequisites' section. The `-RemoteLoading` flag enables your application to use assemblies which have been downloaded from a remote source (such as the server executables you have downloaded from this repository). If you want to omit this flag, you can unblock the downloaded files by following [this blogpost](https://blogs.msdn.microsoft.com/delay/p/unblockingdownloadedfile/).

## The first view
1. Create a new folder within your project an call it 'Views'.
2. Create a new XML file named 'Index.xml' Inside the views folder.
3. Set the build action of the created file to 'Embedded Resource'

![Screenshot Build Action](https://github.com/RandomCodeOrg/ENetFramework/blob/doc/images/buildaction.png?raw=true)

4. Insert the following code into the created 'Index.xml' file

```xml
<?xml version="1.0" encoding="utf-8" ?>
<html xmlns="http://randomcodeorg.github.com/ENetFramework/xhtml"
      xmlns:net="http://randomcodeorg.github.com/ENetFramework" >

  <head>
    <title>My first application</title>
  </head>

  <body>
    <h1>Welcome</h1>
    <p>
      I can use plain old html tages in
      <net:Text Content="combination with framework elements" />!
    </p>
    <p>
      The current time is:
      <i>
        <net:Text Content="$DateTime.Now$"/>
      </i>
    </p>
  </body>

</html>
```
Note that you can use all well known HTML tags in combination with elements introduced by the framework. That's why there are two namespaces used in this example. The default namespace (`xmlns="http://randomcodeorg.github.com/ENetFramework/xhtml"`) is a modified version of the default XHTML namespace, that allows the _new_ elements to be nested within the HTML markup. The _new_ elements (like `<net:Text Content="..." />`) are defined in the namespace declared by `xmlns:net="http://randomcodeorg.github.com/ENetFramework"`.

At this point your application is ready for a first test run. So start it up, navigate to [http://localhost:8080](http://localhost:8080) using your favorite browser and you will see the rendered representation of your view. The result should look like this:

![Screenshot Build Action](https://github.com/RandomCodeOrg/ENetFramework/blob/doc/images/firstrun.png?raw=true)

Note that the displayed time changes with every request. That's because the statement `$DateTime.Now$`, used inside the second `net:Text` element, is compiled once and reevaluated for every request.

## Creating a controller
1. Create a folder named 'Controllers' within the project root directory.
2. Create a class named 'ApplicationController'
3. Open the class and modify it to look like this
```cs
using RandomCodeOrg.ENetFramework.Container;

...

[Managed]
[ApplicationScoped]
public class ApplicationController {


    private DateTime startupTime;

    public DateTime StartupTime {
        get {
            return startupTime;
        }
    }


    [PostConstruct]
    public void Init() {
        startupTime = DateTime.Now;
    }

}
```
The `[Managed]` attribute tells the application container that this is the implementation of a managed resource. Every resource has a predefined lifecycle. The used `ApplicationScoped` attribute means that an instance of this resource should be created during the application startup. The created instance will be available as long as the application runs and disposed during shutdown.

Note that the application container requires an accessible default constructor in order to create an instance of the resources class. **Another warning about constructors**: The construction of a resource requires the application container to do much more work than just calling the appropriate constructor. In fact most of the work is done right after the instantiation of the resources constructor. That's the reason why the resource might not be completely ready at the time the constructor is called. But you can add a `[PostConstruct]` attribute to a public parameterless instance method that will then be called when the resource construction is completed.

## Using a controller
1. To demonstrate the created controller open the 'Views/Index.xml' file.
2. Insert the following XML right before the closing `</html>` tag
```xml
<p>
  The startup time was:
  <i>
    <net:Text Content="$applicationController.StartupTime$"/>
  </i>
</p>
```
3. Save the changes and restart your application

During the evaluation of the used expression (`$applicationController.StartupTime$`) the application server will search for the controller and call the `StartupTime` property. The value returned by the property will then be inserted into the servers response. The resulting output should look like this:

![Screenshot Build Action](https://github.com/RandomCodeOrg/ENetFramework/blob/doc/images/secondrun.png?raw=true)

Note that the second timestamp remains unchanged while the first one is updated for each request.


