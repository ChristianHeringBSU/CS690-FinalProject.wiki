These instructions are for GNU/Linux systems, Windows/Mac/*BSD instructions may differ slighlty.

# Install Required Software
  - Install .NET SDK from [here](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or your OS's package manager
  - Install git from your OS's package manager [examples](https://git-scm.com/install/linux)
# Cloning the Repository
  - Execute the following command:
    - ```git clone https://github.com/ChristianHeringBSU/CS690-FinalProject.git ch_cs690_final && cd ch_cs690_final```
# Running The Project
  - Execute the following commands to run the project:
    - First, cd into the source directory:
      - ```cd src/cs690_final_project_source```
    - Then, run the project:
      - ```dotnet run```
# Release
  - To build the app for release, do the following:
    - ```dotnet build --sc --os win && dotnet build --sc --os linux && dotnet build --sc --os osx```
    - ```cp *.json bin/Debug/net10.0/linux-x64 && cp *.json bin/Debug/net10.0/win-x64 && cp *.json bin/Debug/net10.0/osx-x64```
    - ```tar -czvf cs690-final-project.tar.gz bin/Debug/net10.0/linux-x64 bin/Debug/net10.0/win-x64 bin/Debug/net10.0/osx-x64```
# Pushing Changes Upstream
  - Follow standard git documentation for making a PR to a branch. Sending diff's via email are also accepted.