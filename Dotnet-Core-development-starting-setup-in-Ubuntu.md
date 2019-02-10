
> Steps to start dot net core development in ubuntu

> Step 1:  Add the dot net product feed

 > a) Register the trusted Microsoft signature key:

```
   $ curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
   $ sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg
 
```

 > b) Register the Microsoft Product feed

```
   $ sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-xenial-prod xenial 
   main" > /etc/apt/sources.list.d/dotnetdev.list'

```

> Step 2: Install .NET SDK

```
    $ sudo apt-get update
    $ sudo apt-get install dotnet-sdk-2.0.2

```

> Step 3: Create your app

```
    $ dotnet new console -o myApp
    $ dotnet run

```

> Step 4 : Get an editor

    a) download .deb file from ``` https://code.visualstudio.com/```
    b) ```sudo apt install <<path of .deb file>> ```