Just a basic .Net API created from command line and added docker file and built and run it.

# Create .Net project from command line


-- dotnet new webapi -o MyApiProject

cd MyApiProject
dotnet build

dotnet run

```cmd
# Use the .NET 8 SDK image for building

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MyAPIProject.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

# Use the .NET 8 Runtime image for running

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyAPIProject.dll"]
```

## Run the docker command

```cmd

docker build -t my-api-image .

docker run -d -p 8085:8080 --name my-api-container my-api-image

# 8085 => local machine port, 8080 => container port
```
