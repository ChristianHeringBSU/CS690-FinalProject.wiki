This deployment document is intended for users of GNU/Linux systems. Windows instructions are included below for convenience. Windows/Mac/*BSD users may need to alter these instructions or compile the application from source. See [Development Documentation](https://github.com/ChristianHeringBSU/CS690-FinalProject/wiki/Development-Document) page for more details.

# GNU/Linux (Recommended)
  - ## Download the latest release
    - Go to the [releases page](https://github.com/ChristianHeringBSU/CS690-FinalProject/releases) and download the lastest release archive.
  - # Decompress Binary Archive
    - If you don't already have tar, install it. [Installation Instructions](https://www.gnu.org/software/tar/)
    - ```tar -xzf cs690-final-project.tar.gz```
    - cd into your OS's directory. In this case, we cd into the directory holding the linux binary
      - ```cd bin/Debug/net10.0/linux-x64```
  - # Mark as executable if needed
    - ```chmod +x cs690_final_project_source```
  - # Run the application
    - ```./cs690_final_project_source```

# Windows
  - ## Download the latest release
    - Go to the [releases page](https://github.com/ChristianHeringBSU/CS690-FinalProject/releases) and download the lastest release archive.
  - ## Decompress Binary Archive
    - If you don't already have tar, install it. [Installation Instructions](https://www.gnu.org/software/tar/)
      - ```tar -xzf cs690-final-project.tar.gz```
    - cd into your OS's directory. In this case, we cd into the directory holding the linux binary
      - ```cd bin\Debug\net10.0\win-x64```
  - ## Run the application
    - ```.\cs690_final_project_source```
