# Etapa 1: Compilación
FROM ://microsoft.com AS build
WORKDIR /src

# Copiar el csproj y restaurar dependencias
COPY ["GestionFTTH.Web.csproj", "./"]
RUN dotnet restore "GestionFTTH.Web.csproj"

# Copiar todo el código y publicar en Release
COPY . .
RUN dotnet publish "GestionFTTH.Web.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Etapa 2: Ejecución
FROM ://microsoft.com AS runtime
WORKDIR /app

# Desactivar diagnósticos innecesarios en contenedor y definir puerto
ENV DOTNET_EnableDiagnostics=0
ENV ASPNETCORE_ENVIRONMENT=Production
EXPOSE 80

COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "GestionFTTH.Web.dll"]
