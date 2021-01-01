Deploying is easy, you can deploy this app to run in your local computer,
inside a docker container, or into a Raspberry Pi!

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
have to be a volume to store database and configuration.

1. Clone this repo
2. `docker build -t venjix:latest`
3. `docker volume create myvolume`
4. `docker run --mount source=myvolume,target=/data venjix:latest`
5. Open the app at http://localhost:5000

## Raspberry Pi

Will be updated!
