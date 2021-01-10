Deploying is easy, you can deploy this app to run in your local computer,
inside a docker container, or into a Raspberry Pi! For now, I can't provide
a tutorial on how to deploy this app to Raspberry Pi since I don't have one.

Superadmin account:

```plain
Username: admin
Password: admin
```

## .NET 5

Make sure you have .NET 5 SDK installed to run this app. You will also need a
SCSS compiler to compile CSS needed fot the admin web. If you're using
Visual Studio, you can use **Web Compiler** extension.

1. `git clone https://github.com/fahminlb33/Venjix.git`
2. `cd Venjix`
3. `dotnet restore`
4. `dotnet run`
5. Open the app at http://localhost:5000

## Docker

This is the most straightforward way to run Venjix. Note that the `data` folder
have to be a volume to store the database and configuration.

1. `git clone https://github.com/fahminlb33/Venjix.git`
2. `cd Venjix`
3. `docker build -t venjix:latest`
4. `docker volume create myvolume`
5. `docker run --name venjix -p 5000:80 --mount source=myvolume,target=/data venjix:latest`
6. Open the app at http://localhost:5000

## Raspberry Pi

Will be updated! If you have tried it yourself, please let me know by creating
an issue!
